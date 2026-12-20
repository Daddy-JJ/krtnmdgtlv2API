# Documentation consolidation QA — 2026-10-21

## Scope and baseline

Markdown only, approved across the frontend/backend repositories. No code, test,
config, dependency or generated contract changes. No DB access, migrations, seeds,
workers, real email/payment, commit/push/deploy. Windows PowerShell / Node 22.23.2.
Source baseline: ce53f53de43c277990d04fab8bb3e45376a31359. Historical snapshots name their source
revision so preservation checks remain meaningful after a documentation commit.

## Results

| Check / command | Result | Evidence |
| --- | --- | --- |
| node --test tests/Unit/source-of-truth.test.ts | PASS | 4 passed, 0 failed, 0 skipped |
| npm.cmd run typecheck | PASS | tsc --noEmit, exit 0 |
| Frontend npm.cmd run qa | PASS | Separate frontend: build 172 files; 399 passed, 0 failed/skipped |
| Local documentation checker below | PASS | 36 Markdown files; 155 local links; 5 heading anchors; 9 snapshots; 0 issues |
| Cross-repository handover assertions | PASS | 12 passed, 0 failed/skipped; scope described below |
| git -c core.safecrlf=false diff --check | PASS | No whitespace errors after correction |
| Non-Markdown SHA-256 inventory | PASS | 305 tracked files; identical before/after |
| Browser suite / hosted UAT / backend full DB QA | NOT RUN | Not needed for Markdown-only validation; old frontend browser release hold remains |

Non-Markdown aggregate SHA-256:
`4a560f65411049b34d4184598ed4ac185da6469f47c2bf9891fdedf8c85aa679`.

Both repositories combined: 537 tracked non-Markdown files unchanged. LICENSE and
THIRD-PARTY-NOTICES in frontend remain untouched. Build only recreated ignored dist/.
The backend source-of-truth test's Node 24 baseline assertion is historical text
coverage, NOT proof of the actual hosting runtime. STATUS records that open mismatch.

## Handover review coverage

12 local assertions checked both entrypoints; authority/history separation;
anonymous first publication; immutable recovery identity; verified explicit
claim/edit endpoint; all-tier WhatsApp; account-gated payment versus hosting evidence;
generic read-only/private tables; preserved frontend release hold; unresolved Node
preflight mismatch; FE-D-021 disambiguation/new decisions; module schema existence.
These are documentation consistency checks, not proof that every external agent
will interpret the project correctly. No fresh-agent or real-browser UAT is claimed.

Initial validation found one renamed mail-handoff anchor and one trailing-space
line; both were corrected. An initial ad-hoc snapshot-check delimiter offset was
also corrected before the final run; snapshot bodies were not changed to hide it.

## Reproduce local Markdown/integrity checks

Run the JavaScript below with Node from either repository root (for example paste
into a PowerShell single-quoted here-string and pass it to node -e). It only reads
Git/filesystem, does not fetch or run DB/application code. Compare the reported
nonMarkdown hash with the baseline above; this proves tracked bytes, not hosting.
It checks inline local Markdown links/headings and fenced-block balance, not remote
web links or a full Markdown renderer. Snapshots allow relative-link relocation only.

```javascript
const fs=require('fs'),path=require('path'),cp=require('child_process'),crypto=require('crypto');
const list=(args)=>cp.execFileSync('git',args,{encoding:'utf8'}).trim().split(/\r?\n/).filter(Boolean);
const files=list(['ls-files','--cached','--others','--exclude-standard','--','*.md']);
const issues=[],anchors=new Map();let links=0,anchorChecks=0,snapshots=0;
const text=f=>fs.readFileSync(f,'utf8').replace(/\r\n/g,'\n');
const prose=s=>s.replace(/^\x60\x60\x60[^\n]*\n[\s\S]*?^\x60\x60\x60\s*$/gm,'').replace(/\x60[^\x60\n]+\x60/g,'');
function ids(f){if(anchors.has(f))return anchors.get(f);const seen=new Map(),out=new Set();for(const m of text(f).matchAll(/^#{1,6}\s+(.+)$/gm)){const id=m[1].trim().toLowerCase().replace(/[^\p{L}\p{N}_ -]/gu,'').replace(/ /g,'-');const count=seen.get(id)||0;seen.set(id,count+1);out.add(id+(count?'-'+count:''));}anchors.set(f,out);return out;}
for(const f of files){
 const src=text(f),fences=(src.match(/^\x60\x60\x60/gm)||[]).length;if(fences%2)issues.push({f,issue:'unbalanced code fence'});
 for(const m of prose(src).matchAll(/\[[^\]\n]*\]\(([^)\s]+)\)/g)){
  const href=m[1];if(/^(?:[a-z][a-z0-9+.-]*:|\/\/)/i.test(href))continue;
  const [p,anchor]=href.split('#');const dest=path.resolve(path.dirname(f),decodeURIComponent(p||path.basename(f)));links++;
  if(!fs.existsSync(dest)){issues.push({f,href,issue:'missing local target'});continue;}
  if(anchor&&dest.endsWith('.md')){anchorChecks++;if(!ids(dest).has(decodeURIComponent(anchor)))issues.push({f,href,issue:'missing heading anchor'});}
 }
 if(f.includes('/history/')&&f.endsWith('-before-consolidation.md')){
  const header=src.split('\n---\n\n')[0];
  const original=/Original location: ([\w./-]+\.md)/.exec(header)?.[1]||(f.includes('deployment-before')?'docs/04-DEPLOYMENT.md':null);
  if(!original){issues.push({f,issue:'missing snapshot provenance'});continue;}
  const revision=/Source revision: ([a-f0-9]{40})/.exec(header)?.[1];
  if(!revision){issues.push({f,issue:'missing source revision'});continue;}
  let expected=cp.execFileSync('git',['show',revision+':'+original],{encoding:'utf8'}).replace(/\r\n/g,'\n');
  expected=expected.replace(/(\[[^\]\n]+\]\()([^)\s]+)(\))/g,(all,a,target,z)=>{
   if(/^(?:[a-z][a-z0-9+.-]*:|\/|#)/i.test(target))return all;
   const [p,...anchor]=target.split('#');return a+'../../'+path.posix.normalize(path.posix.join(path.posix.dirname(original),p))+(anchor.length?'#'+anchor.join('#'):'')+z;
  });
  const actual=src.slice(src.indexOf('\n---\n\n')+'\n---\n\n'.length);
  snapshots++;if(actual.trimEnd()!==expected.trimEnd())issues.push({f,issue:'snapshot body differs beyond link relocation'});
 }
}
const runtime=list(['ls-files']).filter(f=>!f.endsWith('.md')).sort(),h=crypto.createHash('sha256');
for(const f of runtime)h.update(f+'\0'+crypto.createHash('sha256').update(fs.readFileSync(f)).digest('hex')+'\n');
const changed=list(['diff','--name-only']).filter(f=>!f.endsWith('.md'));
console.log(JSON.stringify({markdownFiles:files.length,localLinks:links,anchorChecks,snapshots,issues,nonMarkdownChanges:changed,nonMarkdown:{count:runtime.length,sha256:h.digest('hex')}},null,2));
if(issues.length||changed.length)process.exitCode=1;
```

## Delivery boundaries

Active docs select one authority per concern. Compatibility pointers remain at
merged paths; original evidence is in history, not the mandatory startup path.
Current STATUS owns deployment reports, QA blockers and next permissions.
No runtime fix, release or migration is authorized by this report.
