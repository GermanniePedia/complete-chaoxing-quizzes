# Node REPL cells (validated on live Chaoxing courses)

Assumes browser-use skill initialized: `agent`, `browser`, and claimed tab `rtab` exist.
Paste cells into `mcp__node-repl__node_repl`; poll running cells with `node_repl_wait`.
Replace only: chapter ids, question ids, answer letters, quiz titles.

## §1 Globals and helpers

```js
globalThis.wait = function(ms){ return new Promise(function(r){ setTimeout(r, ms); }); };
// baseStudy: current study URL, chapterId value replaced by CHID, all other params kept.
globalThis.baseStudy = 'https://mooc1.chaoxing.com/mycourse/studentstudy?chapterId=CHID&courseId=...&clazzid=...&cpi=...&enc=...&mooc2=1&hidetype=0&fanyaVersion=0&openc=...';
globalThis.qf = rtab.playwright.frameLocator('#iframe').frameLocator('iframe').frameLocator('#frame_content');

globalThis.extractQuiz = async function(){
  return await qf.locator('#form1').evaluate(function(el){
    return Array.prototype.map.call(el.querySelectorAll('.singleQuesId'), function(q){
      return {id: q.id.replace('question',''), opts: Array.prototype.map.call(q.querySelectorAll('li'), function(li,i){
        var s = li.querySelector('span[data]'); var a = li.querySelector('a');
        return {i:i, shown:s?s.textContent.trim():'', data:s?s.getAttribute('data'):'', t:(a?a.textContent.trim():'').slice(0,30)};
      })};
    });
  });
};

// letters = shown letters on first load (== data). Clicks only options not already on.
globalThis.pick = async function(qid, letters){
  var q = qf.locator('#question'+qid);
  var opts = await q.evaluate(function(el){
    return Array.prototype.map.call(el.querySelectorAll('li'), function(li,i){
      var s = li.querySelector('span[data]');
      return {i:i, shown:s?s.textContent.trim():'', data:s?s.getAttribute('data'):'',
              on:/check_answer/.test((s?s.className:'')+' '+li.className)};
    });
  });
  for (var k=0;k<letters.length;k++){
    var o = null;
    for (var j=0;j<opts.length;j++){ if (opts[j].shown===letters[k] || opts[j].data===letters[k]) { o = opts[j]; break; } }
    if (!o) throw new Error('option not found: '+qid+' '+letters[k]);
    if (!o.on){
      await q.locator('li').nth(o.i).evaluate(function(el){ el.click(); });
      await wait(350);
    }
  }
  return await qf.locator('#answer'+qid).inputValue();
};
```

`pick` is idempotent (skips options already on): if §5 reports a mismatch, re-run
`pick` for that question once before submitting.

## §2 Discover quizzes (run on course portal page)

```js
var items = await rtab.playwright.locator('a[href*="chapterId="]').evaluateAll(function(els){
  return els.map(function(a){ return {t:a.textContent.trim().slice(0,40), h:a.getAttribute('href')}; });
});
nodeRepl.write(JSON.stringify(items.filter(function(x){ return x.t.indexOf('章节测验')>=0; })));
```

Extract `chapterId=(\d+)` from each href. Pending vs done: study-page sidebar orange badge vs green ✓ (screenshot).
If the portal exposes no such anchors, click sidebar quiz rows one by one and read `chapterId` from the resulting URL.

## §3 Navigate + extract

```js
await rtab.goto(baseStudy.replace('CHID', '<chapterId>')); await wait(9000);
globalThis.qf = rtab.playwright.frameLocator('#iframe').frameLocator('iframe').frameLocator('#frame_content');
var qs = await extractQuiz(); nodeRepl.write(JSON.stringify(qs));
```

## §4 Screenshot batch (read stems/options; DOM text is garbled)

```js
var ids = ['<id1>','<id2>','<id3>','<id4>','<id5>'];
for (var k=0;k<ids.length;k++){
  await qf.locator('#question'+ids[k]).evaluate(function(el){ el.scrollIntoView({block:'center'}); });
  await wait(500);
  var shot = await rtab.screenshot({format:'png'});
  await nodeRepl.emitImage('data:image/png;base64,'+Buffer.from(shot).toString('base64'));
}
nodeRepl.write('batch done');
```

## §5 Pick + verify hidden values

```js
var want = {'<qid>':'C', '<qid2>':'ABCD'};   // intended DATA letters
var res = {}; var keys = Object.keys(want);
for (var k=0;k<keys.length;k++){ res[keys[k]] = await pick(keys[k], want[keys[k]].split('')); }
var bad = [];
for (var k=0;k<keys.length;k++){
  var expect = want[keys[k]].split('').sort().join('');
  if (res[keys[k]] !== expect) bad.push(keys[k]+':'+res[keys[k]]+'!='+expect);
}
nodeRepl.write(JSON.stringify({res:res, bad:bad}));   // proceed only if bad == []
```

## §6 Submit + verify score

```js
await qf.locator('a.btnSubmit').evaluate(function(el){ el.click(); }); await wait(1800);
var pop = rtab.playwright.locator('#popok');                 // TOP document
var vis = await pop.isVisible();
var txt = vis ? await rtab.playwright.locator('#popcontent').innerText() : '';
if (vis && txt.indexOf('确认提交') >= 0){ await pop.evaluate(function(el){ el.click(); }); }
await wait(9000);
await qf.getByText('<第N章 测验>', {exact:true}).first().evaluate(function(el){ el.scrollIntoView({block:'start'}); });
await wait(600);
var shot = await rtab.screenshot({format:'png'});
await nodeRepl.emitImage('data:image/png;base64,'+Buffer.from(shot).toString('base64'));
nodeRepl.write('submitted, confirm='+vis+' txt='+txt);
```

Expect "第N次作答 本次成绩 100 分" + green sidebar ✓. If < 100, screenshot result rows
(我的答案 / ✓✗ / points) per question to find wrong items before §7.

## §7 Redo + remap + resubmit

```js
await qf.locator('a.jb_btn_bg').first().evaluate(function(el){ el.click(); }); await wait(1500);
var pop = qf.locator('#popok');                              // INSIDE qf, not top doc
var vis = await pop.isVisible();
var txt = vis ? await qf.locator('#popcontent').innerText() : '';
if (vis && txt.indexOf('确认重做') >= 0){ await pop.evaluate(function(el){ el.click(); }); }
await wait(7000);
var now = await extractQuiz();                               // shown letters may have reshuffled
var res = {};
for (var k=0;k<now.length;k++){
  var q = now[k]; var S = want[q.id].split('');
  var targets = q.opts.filter(function(o){ return S.indexOf(o.data)>=0; }).map(function(o){ return o.shown; });
  res[q.id] = await pick(q.id, targets);
}
nodeRepl.write(JSON.stringify(res));                         // compare against sorted want, then §6
```

## §8 Course progress + keep tab

```js
var href = await rtab.playwright.getByText('返回课程', {exact:true}).first().evaluate(function(el){
  var a = el.tagName==='A' ? el : el.closest('a'); return a ? a.href : null;
});
await rtab.goto(href); await wait(9000);
var shot = await rtab.screenshot({format:'png'});
await nodeRepl.emitImage('data:image/png;base64,'+Buffer.from(shot).toString('base64'));
await rtab.markDeliverable();
nodeRepl.write('portal loaded; read 已完成任务点 X/Y from screenshot');
```