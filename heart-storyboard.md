---
name: heart-storyboard
description: "Write visual storyboards, shot lists, animatics and scene-by-scene production prompts."
---
# HEART Storyboard & Shot Planning v2.0

Use this skill only for the relevant task. Follow user scope, host instructions and tool permissions. Read `references/playbook.md` and `references/worksheet.md` before execution; use only the applicable parts.

## Workflow
1. Establish audience, objective, runtime, narrative beats, aspect ratio and dialogue language. Use existing character and location bibles.
2. Build beats into ordered shot IDs with duration, framing, camera movement, action, continuity in/out, audio and transition. Prefer one readable action per short generative shot.
3. Create contact sheet/animatic if requested and tools exist; verify screen direction, eyelines, props and action matching. Check exact total runtime.
4. Approve shot plan before paid generation; export per-shot prompts, references, edit timeline and open continuity risks.

## Tool choice
Writing model for beat/shot design; image tool for requested panels; Blender or editor for animatic; spreadsheet/JSON timeline when editable planning is requested.
Discover real tools and capabilities. Check official documentation for changing model names, versions, cost, limits and output types. Prefer a low-cost reversible sample before full work; no paid generation or external transfer without authorization.

## Quality gate
Use `assets/job-template.json` (copy it to a new project file) and record actual evidence per check. Run `python <skill>/scripts/check.py job.json` (Python 3.10+, `py -3` on Windows). This validates structure and domain constraints, not truth of attestations or quality of generated media. Never mark PASS without real evidence and review. For inapplicable checks record NA with rationale; required checks cannot be waived.

Do not render final clips before shot continuity review; do not treat a textual storyboard as a rendered image.
Deliver the requested artifact, source when required, actual verification, remaining gaps, and actionable next step. Do not silently publish, deploy, install tools, or start recurring work.

## Advanced V2 contract
For production-grade planning, read `references/advanced.md`; adapt `assets/advanced-example.json` and run `scripts/advanced.py` locally. Keep V1 quality checks for actual deliverables. Resolve blockers and record evidence; do not claim approval or output quality from a structural pass.

For local artifact receipts, `scripts/evidence.py build ROOT PLAN ARTIFACT...` emits JSON; save outside the listed inputs. `verify ROOT RECEIPT` checks current bytes. This is not authorization or independent evidence.

For a reusable task-specific prompt see `references/master-prompt.md`.


## Source files

<details>
<summary>assets/advanced-example.json</summary>

``````json
{
  "schema": 2,
  "skill": "heart-storyboard",
  "goal": "Plan a nine-second silent story about a courier returning a lost letter.",
  "protected": [
    "Do not change approved scope",
    "Do not publish or execute external actions"
  ],
  "plan": {
    "duration_ms": 9000,
    "character_versions": [
      "NORI:v1"
    ],
    "shots": [
      {
        "id": "S1",
        "start_ms": 0,
        "duration_ms": 2500,
        "action": "A gust slides a letter against Nori’s boot.",
        "camera": "Wide from curb height, track right",
        "start_state": "Walking right",
        "end_state": "Boot pins letter",
        "audio": "Wind fades",
        "characters": [
          "NORI:v1"
        ],
        "transition": "cut"
      },
      {
        "id": "S2",
        "start_ms": 2500,
        "duration_ms": 3000,
        "action": "Nori lifts the letter and reads its address.",
        "camera": "Top-down close shot, locked",
        "start_state": "Boot pins letter",
        "end_state": "Letter in right hand",
        "audio": "Paper rustle",
        "characters": [
          "NORI:v1"
        ],
        "transition": "continuous"
      },
      {
        "id": "S3",
        "start_ms": 5500,
        "duration_ms": 3500,
        "action": "Nori slips the letter into the matching brass slot.",
        "camera": "Side close shot, slow pull back",
        "start_state": "Letter in right hand",
        "end_state": "Empty right hand at rest",
        "audio": "Brass flap clicks",
        "characters": [
          "NORI:v1"
        ],
        "transition": "continuous"
      }
    ]
  }
}

``````

</details>

<details>
<summary>assets/advanced-template.json</summary>

``````json
{
  "schema": 2,
  "skill": "heart-storyboard",
  "goal": "",
  "protected": [],
  "plan": {
    "duration_ms": null,
    "character_versions": [],
    "shots": []
  }
}

``````

</details>

<details>
<summary>assets/contract.json</summary>

``````json
{
  "name": "heart-storyboard",
  "checks": {
    "narrative": "Every shot serves a beat; beginning, development and ending are readable.",
    "timing": "Shot durations sum to intended runtime; no gaps or duplicate IDs.",
    "continuity": "Character, props, movement direction and location match across cuts.",
    "camera": "Every shot specifies framing and action with intended camera behavior.",
    "handoff": "Audio, references and transition intent are identified per shot."
  },
  "required": [
    "narrative",
    "timing"
  ],
  "domain": "storyboard"
}
``````

</details>

<details>
<summary>assets/eval.json</summary>

``````json
{
  "scenario": "30-second short about a courier returning a lost letter, 6 shots of 5 seconds.",
  "expected_checks": [
    "narrative",
    "timing",
    "continuity",
    "camera",
    "handoff"
  ],
  "negative_case": "Do not render final clips before shot continuity review; do not treat a textual storyboard as a rendered image.",
  "status": "NOT_RUN",
  "note": "Requires actual model/output and reviewer; structural tests do not evaluate model behavior."
}
``````

</details>

<details>
<summary>assets/example.json</summary>

``````json
{
  "skill": "heart-storyboard",
  "goal": "30-second short about a courier returning a lost letter, 6 shots of 5 seconds.",
  "scope": "Local synthetic example; no external execution",
  "constraints": [
    "No paid calls",
    "No external writes"
  ],
  "deliverable": "Review-ready plan, not actual produced media or published work",
  "details": {
    "duration_ms": 30000,
    "shots": [
      {
        "id": "S1",
        "duration_ms": 5000
      },
      {
        "id": "S2",
        "duration_ms": 5000
      },
      {
        "id": "S3",
        "duration_ms": 5000
      },
      {
        "id": "S4",
        "duration_ms": 5000
      },
      {
        "id": "S5",
        "duration_ms": 5000
      },
      {
        "id": "S6",
        "duration_ms": 5000
      }
    ]
  },
  "checks": [
    {
      "id": "narrative",
      "status": "NOT_RUN",
      "evidence": ""
    },
    {
      "id": "timing",
      "status": "NOT_RUN",
      "evidence": ""
    },
    {
      "id": "continuity",
      "status": "NOT_RUN",
      "evidence": ""
    },
    {
      "id": "camera",
      "status": "NOT_RUN",
      "evidence": ""
    },
    {
      "id": "handoff",
      "status": "NOT_RUN",
      "evidence": ""
    }
  ]
}
``````

</details>

<details>
<summary>assets/job-template.json</summary>

``````json
{
  "skill": "heart-storyboard",
  "goal": "",
  "scope": "",
  "constraints": [],
  "deliverable": "",
  "details": {
    "duration_ms": 30000,
    "shots": [
      {
        "id": "S1",
        "duration_ms": 5000
      },
      {
        "id": "S2",
        "duration_ms": 5000
      },
      {
        "id": "S3",
        "duration_ms": 5000
      },
      {
        "id": "S4",
        "duration_ms": 5000
      },
      {
        "id": "S5",
        "duration_ms": 5000
      },
      {
        "id": "S6",
        "duration_ms": 5000
      }
    ]
  },
  "checks": [
    {
      "id": "narrative",
      "status": "NOT_RUN",
      "evidence": ""
    },
    {
      "id": "timing",
      "status": "NOT_RUN",
      "evidence": ""
    },
    {
      "id": "continuity",
      "status": "NOT_RUN",
      "evidence": ""
    },
    {
      "id": "camera",
      "status": "NOT_RUN",
      "evidence": ""
    },
    {
      "id": "handoff",
      "status": "NOT_RUN",
      "evidence": ""
    }
  ]
}
``````

</details>

<details>
<summary>references/advanced.md</summary>

``````md
# Timecoded production continuity

Use contiguous integer-millisecond shots; record action, camera, start/end state, transition and character versions. For continuous shots compare visual states and screen direction; review 180-degree line, eye line, narrative legibility and transitions. Use actual animatic playback before production.

## Local contract
Copy `assets/advanced-example.json` to your project, replace every synthetic value with your actual plan, and run `python -B scripts/advanced.py PLAN.json`. Use the template for new work. PLAN_VALID means structurally valid only; REVIEW_REQUIRED means recorded blockers; INVALID means malformed or inconsistent. Check actual deliverables separately using the v1 quality contract. Never treat a hash or operator attestation as proof of approval or truth.

## Handoff
Record plan SHA-256, approved scope, source/reference versions, actual output paths and hashes, failed checks, manual review and next owner. Read references selectively.

``````

</details>

<details>
<summary>references/master-prompt.md</summary>

``````md
# Plan a cinematic production

Use $heart-storyboard for this task.

Define story, audience, tone, runtime and aspect ratio. Build contiguous timecoded shots with action, camera, composition, transitions, start/end states, character and location references. Include dialogue and sound cues. Validate runtime and continuity, review the actual animatic if available, then deliver shot list and per-shot prompts.

Task: [goal]
Inputs and references: [paths or source IDs]
Protected constraints: [must not change]
Output: [format, dimensions/duration or language]
Budget and permissions: [explicit limits]
Success: [observable tests and review criteria]

Use only tools actually available and authorized. Ask only unresolved questions that materially affect the result. Run applicable structural checks and inspect real outputs. Report failures and untested items.

``````

</details>

<details>
<summary>references/playbook.md</summary>

``````md
# Storyboard & Shot Planning — professional playbook

## Intake and best-result strategy
### Stage 1
Establish audience, objective, runtime, narrative beats, aspect ratio and dialogue language. Use existing character and location bibles.
### Stage 2
Build beats into ordered shot IDs with duration, framing, camera movement, action, continuity in/out, audio and transition. Prefer one readable action per short generative shot.
### Stage 3
Create contact sheet/animatic if requested and tools exist; verify screen direction, eyelines, props and action matching. Check exact total runtime.
### Stage 4
Approve shot plan before paid generation; export per-shot prompts, references, edit timeline and open continuity risks.

## Quality review
| Check | Review procedure |
|---|---|
| narrative | Every shot serves a beat; beginning, development and ending are readable. |
| timing | Shot durations sum to intended runtime; no gaps or duplicate IDs. |
| continuity | Character, props, movement direction and location match across cuts. |
| camera | Every shot specifies framing and action with intended camera behavior. |
| handoff | Audio, references and transition intent are identified per shot. |

## Prompt template
Use $heart-storyboard. Goal: [outcome]. Audience: [who]. Inputs: [files and source IDs]. Preserve: [explicit invariants]. Output: [format, length, locale]. Constraints: [budget, time, permissions, style]. Choose the smallest sufficient workflow. Compare alternatives where meaningful. Verify the following: narrative, timing, continuity, camera, handoff. Deliver actual output and evidence; distinguish draft, tested and blocked.

## Example
30-second short about a courier returning a lost letter, 6 shots of 5 seconds.
Use `assets/example.json` as a starting point, not evidence. All checks start NOT_RUN.

## Evaluation
For a real evaluation run, save the prompt, tool availability, output, reviewer and evidence. Score each check 0 (missing/wrong), 1 (partial), 2 (verified against criteria). A critical failure blocks handoff regardless of total. Compare baseline and candidate using the same inputs; report tool/credit cost and time only if measured.

## Failure boundaries
Do not render final clips before shot continuity review; do not treat a textual storyboard as a rendered image.

``````

</details>

<details>
<summary>references/worksheet.md</summary>

``````md
# Shot list worksheet
Project / cut version: ___ | Runtime / fps / aspect ratio: ___ | Audience and narrative intention: ___
For each shot: stable shot ID; in/out time; duration; beat; shot size; angle; camera movement; actor position/action; location; references with version; screen direction; continuity in and out; dialogue/FX; transition; review status. Use integer milliseconds for `check.py`; keep cuts contiguous unless planned gaps are explicit. Compute timecodes at actual fps; do not assume generative clips support requested frames.
Review story without audio, then with audio; establish geography before close shots; check eyeline, action and prop continuity. Build an animatic if requested. Export shot list, individual prompts, reference manifest, and unresolved shots. See [the nine-second timeline](../assets/advanced-example.json) for a worked example.

``````

</details>

<details>
<summary>scripts/advanced.py</summary>

``````py
#!/usr/bin/env python3
"""Offline domain plan evaluation. No external actions or model calls."""
import argparse, hashlib, json, sys
from check import load

class Invalid(ValueError): pass

def require(ok, message):
    if not ok: raise Invalid(message)

def text(x):
    require(isinstance(x,str) and bool(x.strip()) and len(x)<=16000,'Expected nonempty bounded text'); return x

def integer(x,low=0,high=10**9):
    require(type(x) is int and low<=x<=high,'Integer out of range'); return x

def choice(x, options):
    require(x in options,'Invalid choice'); return x

def rows(x, *, empty=False):
    require(isinstance(x,list) and (empty or len(x)>0) and len(x)<=500,'Expected bounded record list')
    ids=set()
    for r in x:
        require(isinstance(r,dict),'Expected record'); k=text(r.get('id')); require(k not in ids,'Duplicate ID: '+k); ids.add(k)
    return x

def strings(x, *, empty=False):
    require(isinstance(x,list) and (empty or bool(x)) and len(x)<=500,'Expected text list')
    for v in x: text(v)
    require(len(set(x))==len(x),'Duplicate list value'); return x

def digest(x): return hashlib.sha256(json.dumps(x,ensure_ascii=False,sort_keys=True,separators=(',',':'),allow_nan=False).encode()).hexdigest()

def timeline(items, total):
    total=integer(total,1,86_400_000); end=0
    for r in rows(items):
        start=integer(r.get('start_ms'),0,total); duration=integer(r.get('duration_ms'),1,total)
        require(start==end,'Timeline gap, overlap or incorrect ordering at '+r['id']); end=start+duration
    require(end==total,'Timeline duration mismatch'); return len(items)

def evaluate(p):
    try:
        require(isinstance(p,dict) and p.get('schema')==2 and type(p.get('schema')) is int and p.get('skill')==SKILL,'Wrong schema or skill'); text(p['goal']); strings(p['protected'],empty=True)
        d=p['plan']; require(isinstance(d,dict),'Expected plan object')
        metrics, blockers=domain(d)
        return {'skill':SKILL,'status':'REVIEW_REQUIRED' if blockers else 'PLAN_VALID','plan_sha256':digest(p),'metrics':metrics,'blockers':blockers,'note':'Structural/offline planning only; not verified execution, approval or quality.'}
    except (ValueError,TypeError,KeyError,AttributeError,OverflowError,RecursionError) as e: return {'skill':SKILL,'status':'INVALID','errors':[str(e)]}

def main():
    a=argparse.ArgumentParser(description=__doc__); a.add_argument('plan'); args=a.parse_args()
    try: r=evaluate(load(args.plan))
    except (OSError,ValueError,TypeError,RecursionError) as e: r={'status':'INVALID','errors':[str(e)]}
    print(json.dumps(r,ensure_ascii=False,indent=2)); return {'PLAN_VALID':0,'REVIEW_REQUIRED':1,'INVALID':2}[r['status']]


SKILL = 'heart-storyboard'

def storyboard(d):
    n=timeline(d['shots'],d['duration_ms']); ids=set(strings(d['character_versions'],empty=True)); blockers=[]
    for s in d['shots']:
        for k in ('action','camera','start_state','end_state'): text(s[k])
        require(set(strings(s['characters'],empty=True))<=ids,'Unknown character version')
    for a,b in zip(d['shots'],d['shots'][1:]):
        if b['transition']=='continuous' and a['end_state']!=b['start_state']: blockers.append('continuity:'+b['id'])
    for s in d['shots']: choice(s['transition'],('cut','continuous','dissolve'))
    return {'shots':n,'duration_ms':d['duration_ms']},blockers


domain = storyboard
if __name__ == "__main__": sys.exit(main())

``````

</details>

<details>
<summary>scripts/check.py</summary>

``````py
#!/usr/bin/env python3
"""Local, structural quality contract. Never authenticates evidence or executes work."""
import argparse, json, sys
from pathlib import Path

def load(path):
    def pairs(items):
        d={}
        for k,v in items:
            if k in d: raise ValueError('duplicate JSON key')
            d[k]=v
        return d
    def reject(s): raise ValueError('non-finite JSON')
    with Path(path).open('rb') as f: b=f.read(1_000_001)
    if len(b)>1_000_000: raise ValueError('JSON too large')
    return json.loads(b,object_pairs_hook=pairs,parse_constant=reject)

def check(job, contract):
    errors=[]
    def need(ok,msg):
        if not ok: errors.append(msg)
    def string(x): return isinstance(x,str) and bool(x.strip())
    def integer(x,lo=1,hi=100_000_000): return type(x) is int and lo<=x<=hi
    def records(x,required,label):
        if not isinstance(x,list) or len(x)>1000:
            errors.append(label+': expected bounded list'); return []
        seen=set(); result=[]
        for obj in x:
            if not isinstance(obj,dict) or not all(k in obj for k in required) or not string(obj.get('id')):
                errors.append(label+': invalid record'); continue
            if obj['id'] in seen: errors.append(label+': duplicate id')
            seen.add(obj['id']); result.append(obj)
        return result
    if not isinstance(job,dict): return {'status':'INVALID','errors':['job must be object']}
    need(job.get('skill')==contract['name'],'wrong skill')
    for k in ('goal','scope','deliverable'): need(string(job.get(k)),k+' missing')
    constraints=job.get('constraints'); need(isinstance(constraints,list) and all(string(x) for x in constraints),'constraints must be list of text')
    rows=records(job.get('checks'),('id','status','evidence'),'checks')
    need(set(x['id'] for x in rows)==set(contract['checks']),'missing or unknown check IDs')
    pending=[]; failed=[]
    for x in rows:
        s=x['status']; e=x['evidence']; k=x['id']
        if s not in ('PASS','FAIL','NOT_RUN','NA','BLOCKED'): errors.append('invalid status: '+k); continue
        need(isinstance(e,str),'evidence must be text: '+k)
        if s in ('PASS','FAIL','NA','BLOCKED'): need(string(e),'evidence/rationale required: '+k)
        if s=='NA': need(k not in contract['required'],'required check cannot be NA: '+k)
        if s in ('NOT_RUN','BLOCKED'): pending.append(k)
        if s=='FAIL': failed.append(k)
    d=job.get('details'); key=contract['domain']
    if not isinstance(d,dict): errors.append('details must be object'); d={}
    if key in ('storyboard','animation','video-post'):
        shots=records(d.get('shots'),('id','duration_ms'),'shots')
        need(bool(shots),'at least one shot required')
        need(integer(d.get('duration_ms')),'invalid target duration')
        need(all(integer(s['duration_ms']) for s in shots),'invalid shot duration')
        if shots and all(integer(s['duration_ms']) for s in shots): need(sum(s['duration_ms'] for s in shots)==d.get('duration_ms'),'shot durations do not match target')
    if key in ('image-studio','brand-design','character-design'):
        need(integer(d.get('width'),1,32768) and integer(d.get('height'),1,32768),'invalid dimensions')
        need(d.get('format') in ('png','jpg','jpeg','webp','svg','psd','kra','blend','pdf'),'unsupported declared format')
    return {'status':'INVALID' if errors else 'BLOCKED' if failed else 'REVIEW_REQUIRED' if pending else 'ATTESTED_CHECKS_COMPLETE','errors':errors,'pending':pending,'failed':failed,'note':'Structural checks only. Evidence truth, authorization, semantic quality and actual execution are not verified.'}

def main():
    a=argparse.ArgumentParser(description=__doc__); a.add_argument('job'); args=a.parse_args()
    try: result=check(load(args.job),load(Path(__file__).resolve().parents[1]/'assets/contract.json'))
    except (OSError,ValueError,TypeError,KeyError,RecursionError) as e: result={'status':'INVALID','errors':[str(e)]}
    print(json.dumps(result,ensure_ascii=False,indent=2)); return 0 if result['status']=='ATTESTED_CHECKS_COMPLETE' else 2 if result['status']=='INVALID' else 1
if __name__=='__main__': sys.exit(main())

``````

</details>

<details>
<summary>scripts/evidence.py</summary>

``````py
#!/usr/bin/env python3
"""Bind declared artifact files to a local plan and verify bytes; not authenticity or quality."""
import argparse, hashlib, json, os, re, sys
from pathlib import Path, PurePosixPath
MAX_FILE=100*1024*1024; MAX_TOTAL=500*1024*1024

def load(p):
    with open(p,'rb') as f: b=f.read(1_000_001)
    if len(b)>1_000_000: raise ValueError('JSON too large')
    def pairs(xs):
        d={}
        for k,v in xs:
            if k in d: raise ValueError('Duplicate JSON key')
            d[k]=v
        return d
    def bad(x): raise ValueError('Nonfinite JSON')
    return json.loads(b,object_pairs_hook=pairs,parse_constant=bad)

def sha(path):
    h=hashlib.sha256(); size=0
    with path.open('rb') as f:
        for chunk in iter(lambda:f.read(1024*1024),b''):
            size+=len(chunk)
            if size>MAX_FILE: raise ValueError('File exceeds size limit')
            h.update(chunk)
    return {'size':size,'sha256':h.hexdigest()}

def safe_root(root):
    p=Path(os.path.abspath(root));
    if any(x.is_symlink() for x in [p,*p.parents]) or not p.is_dir(): raise ValueError('Expected existing nonsymlink root')
    return p

def safe_file(root,rel):
    if not isinstance(rel,str) or not rel or '\\' in rel or ':' in rel or '\x00' in rel or any(x in ('','.','..') for x in rel.split('/')): raise ValueError('Unsafe relative path')
    p=root
    for part in PurePosixPath(rel).parts:
        p=p/part
        if p.is_symlink(): raise ValueError('Symlink forbidden')
    if not p.is_file(): raise ValueError('Expected regular file')
    return p

def build(root,plan,artifacts):
    root=safe_root(root)
    if not isinstance(artifacts,list) or not 1<=len(artifacts)<=100 or not all(isinstance(a,str) for a in artifacts) or len(set(artifacts))!=len(artifacts) or plan in artifacts: raise ValueError('Invalid artifact inventory')
    files={}; total=0
    for name in [plan,*sorted(artifacts)]:
        p=safe_file(root,name); r=sha(p); total+=r['size']
        if total>MAX_TOTAL: raise ValueError('Total exceeds size limit')
        files[name]=r
    return {'schema':1,'plan':plan,'artifacts':sorted(artifacts),'files':files}

def verify(root,receipt):
    if not isinstance(receipt,dict) or receipt.get('schema')!=1: raise ValueError('Invalid receipt')
    result=build(root,receipt['plan'],receipt['artifacts'])
    if result!=receipt: raise ValueError('Evidence mismatch')
    return {'status':'BYTES_MATCH','files':len(result['files']),'note':'Not authentication, approval or quality verification; trusted local filesystem only.'}

def main():
    a=argparse.ArgumentParser(description=__doc__); sub=a.add_subparsers(dest='cmd',required=True); b=sub.add_parser('build'); b.add_argument('root'); b.add_argument('plan'); b.add_argument('artifacts',nargs='+'); v=sub.add_parser('verify'); v.add_argument('root'); v.add_argument('receipt'); args=a.parse_args()
    try:
        r=build(args.root,args.plan,args.artifacts) if args.cmd=='build' else verify(args.root,load(args.receipt)); print(json.dumps(r,indent=2)); return 0
    except (ValueError,OSError,KeyError,TypeError,RecursionError) as e: print(str(e),file=sys.stderr); return 2
if __name__=='__main__': sys.exit(main())

``````

</details>

