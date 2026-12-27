---
name: heart-character-design
description: "Develop original consistent character concepts, model sheets, turnarounds and expression libraries for animation or games."
---
# HEART Character Design v2.0

Use this skill only for the relevant task. Follow user scope, host instructions and tool permissions. Read `references/playbook.md` and `references/worksheet.md` before execution; use only the applicable parts.

## Workflow
1. Define role, age range, personality, silhouette, style, setting and audience; distinguish original design from an authorized existing reference.
2. Lock a character bible: front/side/back/three-quarter, proportions, face anchors, outfit layers, accessories, palette and scale; assign stable ID and version.
3. Explore silhouette then linework then color; generate or draw reference sheets, expression and pose tests; compare all views against bible.
4. Freeze approved design for downstream shots; supply transparent assets or editable rig-ready layers only if genuinely produced; document deviations.

## Tool choice
Image editing/generation for visual drafts; Krita/Photoshop for layered 2D; Blender for 3D topology and rigging; use reference controls only when supported.
Discover real tools and capabilities. Check official documentation for changing model names, versions, cost, limits and output types. Prefer a low-cost reversible sample before full work; no paid generation or external transfer without authorization.

## Quality gate
Use `assets/job-template.json` (copy it to a new project file) and record actual evidence per check. Run `python <skill>/scripts/check.py job.json` (Python 3.10+, `py -3` on Windows). This validates structure and domain constraints, not truth of attestations or quality of generated media. Never mark PASS without real evidence and review. For inapplicable checks record NA with rationale; required checks cannot be waived.

No copying protected character assets without permission, or claiming consistent identity from prompt/seed alone.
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
  "skill": "heart-character-design",
  "goal": "Plan a nine-second silent story about a courier returning a lost letter.",
  "protected": [
    "Do not change approved scope",
    "Do not publish or execute external actions"
  ],
  "plan": {
    "character_id": "NORI",
    "version": "v1",
    "anchors": [
      "mustard raincoat",
      "square indigo satchel on left hip",
      "teal boots"
    ],
    "views": [
      {
        "id": "V0",
        "angle": "front",
        "version": "v1",
        "anchors": [
          "mustard raincoat",
          "square indigo satchel on left hip",
          "teal boots"
        ],
        "review": "pending"
      },
      {
        "id": "V1",
        "angle": "side",
        "version": "v1",
        "anchors": [
          "mustard raincoat",
          "square indigo satchel on left hip",
          "teal boots"
        ],
        "review": "pending"
      },
      {
        "id": "V2",
        "angle": "back",
        "version": "v1",
        "anchors": [
          "mustard raincoat",
          "square indigo satchel on left hip",
          "teal boots"
        ],
        "review": "pending"
      },
      {
        "id": "V3",
        "angle": "three-quarter",
        "version": "v1",
        "anchors": [
          "mustard raincoat",
          "square indigo satchel on left hip",
          "teal boots"
        ],
        "review": "pending"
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
  "skill": "heart-character-design",
  "goal": "",
  "protected": [],
  "plan": {
    "character_id": null,
    "version": null,
    "anchors": [],
    "views": []
  }
}

``````

</details>

<details>
<summary>assets/contract.json</summary>

``````json
{
  "name": "heart-character-design",
  "checks": {
    "identity": "Compare locked facial and silhouette anchors across views.",
    "turnaround": "Check front, profile, back and three-quarter views for consistent scale.",
    "expression": "Inspect expressions and pose range without identity drift.",
    "palette": "Check locked clothing, materials and palette.",
    "handoff": "Record character ID/version and rig or layer requirements."
  },
  "required": [
    "identity",
    "turnaround"
  ],
  "domain": "character-design"
}
``````

</details>

<details>
<summary>assets/eval.json</summary>

``````json
{
  "scenario": "Original raincoat-wearing courier character with stable mustard coat and square satchel.",
  "expected_checks": [
    "identity",
    "turnaround",
    "expression",
    "palette",
    "handoff"
  ],
  "negative_case": "No copying protected character assets without permission, or claiming consistent identity from prompt/seed alone.",
  "status": "NOT_RUN",
  "note": "Requires actual model/output and reviewer; structural tests do not evaluate model behavior."
}
``````

</details>

<details>
<summary>assets/example.json</summary>

``````json
{
  "skill": "heart-character-design",
  "goal": "Original raincoat-wearing courier character with stable mustard coat and square satchel.",
  "scope": "Local synthetic example; no external execution",
  "constraints": [
    "No paid calls",
    "No external writes"
  ],
  "deliverable": "Review-ready plan, not actual produced media or published work",
  "details": {
    "width": 1024,
    "height": 1024,
    "format": "png"
  },
  "checks": [
    {
      "id": "identity",
      "status": "NOT_RUN",
      "evidence": ""
    },
    {
      "id": "turnaround",
      "status": "NOT_RUN",
      "evidence": ""
    },
    {
      "id": "expression",
      "status": "NOT_RUN",
      "evidence": ""
    },
    {
      "id": "palette",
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
  "skill": "heart-character-design",
  "goal": "",
  "scope": "",
  "constraints": [],
  "deliverable": "",
  "details": {
    "width": 1024,
    "height": 1024,
    "format": "png"
  },
  "checks": [
    {
      "id": "identity",
      "status": "NOT_RUN",
      "evidence": ""
    },
    {
      "id": "turnaround",
      "status": "NOT_RUN",
      "evidence": ""
    },
    {
      "id": "expression",
      "status": "NOT_RUN",
      "evidence": ""
    },
    {
      "id": "palette",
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
# Versioned character bible

Lock proportions, silhouette, face anchors, costume layers, palette and accessories. Review front, side, back and three-quarter views individually. Test expression extremes and poses; use a fixed character version across all shots. If an anchor changes, bump the version and review affected shots. Metadata matching does not prove visual identity.

## Local contract
Copy `assets/advanced-example.json` to your project, replace every synthetic value with your actual plan, and run `python -B scripts/advanced.py PLAN.json`. Use the template for new work. PLAN_VALID means structurally valid only; REVIEW_REQUIRED means recorded blockers; INVALID means malformed or inconsistent. Check actual deliverables separately using the v1 quality contract. Never treat a hash or operator attestation as proof of approval or truth.

## Handoff
Record plan SHA-256, approved scope, source/reference versions, actual output paths and hashes, failed checks, manual review and next owner. Read references selectively.

For actual trusted files use `python -B scripts/media_quality.py image PATH` (Pillow optional) or `python -B scripts/media_quality.py wav PATH` (16-bit PCM WAV). Inspect perceptual quality separately.

``````

</details>

<details>
<summary>references/master-prompt.md</summary>

``````md
# Build a consistent character library

Use $heart-character-design for this task.

Create a versioned character bible: front, side, back, three-quarter views, proportions, silhouette, clothing, palette, facial anchors and accessories. Start with silhouette, then linework, then color. Test expression extremes and poses. Preserve the approved version in all subsequent shots; do not silently redesign. Deliver actual model sheets or editable assets only if produced.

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
# Character Design — professional playbook

## Intake and best-result strategy
### Stage 1
Define role, age range, personality, silhouette, style, setting and audience; distinguish original design from an authorized existing reference.
### Stage 2
Lock a character bible: front/side/back/three-quarter, proportions, face anchors, outfit layers, accessories, palette and scale; assign stable ID and version.
### Stage 3
Explore silhouette then linework then color; generate or draw reference sheets, expression and pose tests; compare all views against bible.
### Stage 4
Freeze approved design for downstream shots; supply transparent assets or editable rig-ready layers only if genuinely produced; document deviations.

## Quality review
| Check | Review procedure |
|---|---|
| identity | Compare locked facial and silhouette anchors across views. |
| turnaround | Check front, profile, back and three-quarter views for consistent scale. |
| expression | Inspect expressions and pose range without identity drift. |
| palette | Check locked clothing, materials and palette. |
| handoff | Record character ID/version and rig or layer requirements. |

## Prompt template
Use $heart-character-design. Goal: [outcome]. Audience: [who]. Inputs: [files and source IDs]. Preserve: [explicit invariants]. Output: [format, length, locale]. Constraints: [budget, time, permissions, style]. Choose the smallest sufficient workflow. Compare alternatives where meaningful. Verify the following: identity, turnaround, expression, palette, handoff. Deliver actual output and evidence; distinguish draft, tested and blocked.

## Example
Original raincoat-wearing courier character with stable mustard coat and square satchel.
Use `assets/example.json` as a starting point, not evidence. All checks start NOT_RUN.

## Evaluation
For a real evaluation run, save the prompt, tool availability, output, reviewer and evidence. Score each check 0 (missing/wrong), 1 (partial), 2 (verified against criteria). A critical failure blocks handoff regardless of total. Compare baseline and candidate using the same inputs; report tool/credit cost and time only if measured.

## Failure boundaries
No copying protected character assets without permission, or claiming consistent identity from prompt/seed alone.

``````

</details>

<details>
<summary>references/worksheet.md</summary>

``````md
# Character bible (one sheet per version)
Character ID / version: ___ | Role / personality: ___ | Age category / setting: ___
Silhouette anchors: ___ | Height and head-to-body proportions: ___ | Face anchors (eyes, jaw, nose, hair): ___ | Asymmetry and handedness: ___
Outfit layers: ___ | Prop/side/attachment: ___ | Palette HEX: ___ | Line weight / material: ___
Required views: front, 3/4, side, back. Align eye line, shoulder, hip, feet and overall height on a common scale. Expression grid: neutral, smile, fear, anger, surprise, tired. Pose grid: standing, walking, reaching, sitting. Keep design fixed; approve version before shots. For rigging, specify 2D layer separation or 3D topology/rig requirements. Reject changes to anchor geometry, scale, accessory side and palette unless intentional. Export editable rig/layers only when produced, not as a claimed feature of a raster image.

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


SKILL = 'heart-character-design'

def character_design(d):
    text(d['character_id']); text(d['version']); anchors=strings(d['anchors']); required={'front','side','back','three-quarter'}; views=rows(d['views']); seen=set(); blockers=[]
    for v in views:
        angle=choice(v['angle'],tuple(required)); require(angle not in seen,'Duplicate view angle'); seen.add(angle); require(v['version']==d['version'],'Character version drift'); require(set(strings(v['anchors']))==set(anchors),'Missing or changed anchor');
        if v['review']!='accepted': choice(v['review'],('pending','rejected')); blockers.append(v['id'])
    require(seen==required,'Missing turnaround view'); return {'views':len(views),'anchors':len(anchors)},blockers


domain = character_design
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

<details>
<summary>scripts/media_quality.py</summary>

``````py
#!/usr/bin/env python3
"""Inspect trusted raster images or PCM WAV locally. No network or generation."""
import argparse,json,math,sys,wave,struct
from pathlib import Path

def inspect_image(path):
    from PIL import Image
    p=Path(path)
    if any(x.is_symlink() for x in [p,*p.absolute().parents]) or not p.is_file() or p.stat().st_size>100_000_000: raise ValueError('Expected bounded regular image file')
    with Image.open(p,formats=['PNG','JPEG','WEBP']) as im:
        w,h=im.size
        if w*h>40_000_000 or getattr(im,'n_frames',1)!=1: raise ValueError('Only single frame, max 40 megapixels')
        fmt=im.format; mode=im.mode; im.verify()
    with Image.open(p,formats=['PNG','JPEG','WEBP']) as im: im.load()
    return {'format':fmt,'width':w,'height':h,'mode':mode,'decoded':True,'not_verified':['reference fidelity','aesthetic quality','rights','text accuracy']}

def inspect_wav(path):
    p=Path(path)
    if any(x.is_symlink() for x in [p,*p.absolute().parents]) or not p.is_file() or p.stat().st_size>100_000_000: raise ValueError('Expected bounded regular WAV')
    with wave.open(str(p),'rb') as f:
        n=f.getnframes(); rate=f.getframerate(); channels=f.getnchannels()
        if f.getsampwidth()!=2 or not 1<=channels<=8 or not 8000<=rate<=192000 or not 0<n<=rate*600: raise ValueError('Only bounded 16-bit PCM WAV, up to 10 minutes')
        peak=0; clipped=0; count=0; squares=0
        while True:
            buf=f.readframes(8192)
            if not buf: break
            for (s,) in struct.iter_unpack('<h',buf):
                peak=max(peak,abs(s)); clipped+=int(s in (-32768,32767)); count+=1; squares+=s*s
        if count!=n*channels: raise ValueError('Truncated WAV data')
    return {'duration_seconds':n/rate,'sample_rate':rate,'channels':channels,'peak_dbfs':20*math.log10(peak/32768) if peak else None,'rms_dbfs':20*math.log10(math.sqrt(squares/count)/32768) if squares else None,'full_scale_samples':clipped,'samples':count,'not_verified':['LUFS','true peak','intelligibility','rights']}

def main():
    a=argparse.ArgumentParser(description=__doc__); a.add_argument('kind',choices=['image','wav']); a.add_argument('path'); args=a.parse_args()
    try: print(json.dumps((inspect_image if args.kind=='image' else inspect_wav)(args.path),indent=2)); return 0
    except (OSError,ValueError,ImportError,RuntimeError,wave.Error,struct.error) as e: print(str(e),file=sys.stderr); return 2
if __name__=='__main__': sys.exit(main())

``````

</details>

