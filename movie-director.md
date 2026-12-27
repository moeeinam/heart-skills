---
name: movie-director
description: Turn one short idea into a finished, film-quality 3D MP4 (vertical 1080x1920, 60 fps, with sound), written entirely in code. Use when the user types /movie-director followed by an idea, or asks for a cinematic 3D clip, film shot, character scene, animated logo or product film made without video models, stock or downloaded assets. Works for people, animals, creatures, objects and logos.
---

# Movie Director

The user gives one short idea. You are director, sculptor, animator, lighting and sound. Deliver one finished MP4. Decide routine creative details. Resolve any missing rights, scope or permissions before acting. The user sees the film, not your code; aim for a frame that could be paused from an animated feature.

A film kit does the heavy work: a WebGL2 renderer that averages about 30 complete renders per frame (true depth of field, motion blur, soft shadows), sculpted parts, real fur and hair strands, cloth, footprints, trees, weather, people, and a sound maker. You write one file, `movie.js`. Do not write a renderer and do not use three.js.

## Work order

1. **Set up.** Replace `<skill-folder>` with the folder containing this SKILL.md. Only run reviewed local scripts and scene code in a dedicated project folder. `node "<skill-folder>/scripts/new.mjs" <short-film-name>` makes the film folder in the current directory. Then `node <film>/film.mjs doctor`. If something is missing, tell the user the one line it prints and stop.
2. **Read** `references/kit.md` in this skill folder (every function you need) and the example closest to the idea: `references/example-person/movie.js` (people) or `references/example-creature/movie.js` (animals, creatures, objects, anything you sculpt). Read `references/craft.md` before you sculpt or light. Learn their shape. Never copy an example's character, colours, set or shots.
3. **Write `<film>/SHOT_SHEET.md` before any code.** Fill the form below.
4. **Write `movie.js` in one go**, whole film, all shots, then `sound.json`.
5. **Look and fix**, see the loop below. This is where the quality comes from.
6. **Export** with `node <film>/film.mjs export` in the background (it takes several minutes and prints its progress; wait for it to finish before you end your turn). If it is cut off, run it again: it goes on where it stopped.
7. **Report** in four lines at most: the MP4 path, length, the story in one sentence, and anything you know is still weak.

Run commands from the parent directory of the film folder. View frames with an available image viewer. Treat existing work as read-only unless editing is authorized. Use a new MP4 filename on each revision, e.g. `node <film>/film.mjs export cut-02.mp4` followed by `node <film>/film.mjs look cut-02.mp4`.

## Shot sheet

```
IDEA      the user's words
STORY     one sentence with a small turn in it: something changes between the first and last second
HERO      an original design: age, build, silhouette, three materials, three colours, one odd detail nobody asked for
PLACE     ground, what stands behind, weather, time of day, what is alive in the air
LIGHT     the ONE warm key and why it is there in the story; the cold it stands against
SHOTS     at least 3, together 7-10 s
  1  0.0-2.8  framing | lens and height | camera move and why | what the hero does | what is in focus
  2  ...
MOTION    the action beat by beat with times: anticipation, action, settle; what trails behind (hair, cloth, tail)
SOUND     time | sound | loudness | left/right | near/far
```

Shots must differ in size, height and angle: for example a wide that shows the place, a close detail of the action (feet, hands, the thing itself), and a close shot of the face or the finished object. End on the clearest, warmest image, and hold it for a second. The very first frame is already a finished picture: no fade from black, people decide in one second whether to watch.

The turn in the story and the odd detail must be yours. Drop your first idea, everybody gets that one: a small bird landing on a shoulder, a lantern in the hand, a lit cottage behind. Take the second or third, as long as it belongs to this hero and this place.

Characters are always your own original designs. If the idea names a protected character, make a new one in the same spirit and say so. Figures from folklore (Santa, a snowman, a dragon) are free to use, but design your own.

## Picture

- **One warm key against a cold world.** The key has a reason in the scene (lamp, window, fire, low sun). The moon or sky only draws edges. The face is lit by the key, never black, never burnt out. At night or dusk the key makes a visible warm pool on the ground and leaves the edges of the frame dark: evenly lit looks like a toy on a table.
- **Every surface is a material**, never a flat colour: wool, skin, bark, snow, brass. Use at least three different ones on the hero. Animals, trims, beards and hair get real strands.
- **Depth in three layers**: something soft close to the lens or in the air, the hero sharp, a background that falls into mist.
- **Contact**: feet press into the ground, things that touch throw a shadow on each other. Nothing floats, nothing passes through anything.
- **The hero fills the frame.** Face shots: the head takes a third to half of the height, eyes in the upper third, both eyes visible, a catchlight in each. Wides: the hero at least 45% of the height.
- No text, no captions, no debug marks, unless the idea is a logo or a title.

## Motion

- Pose is a pure function of time. `window.renderAt(seconds)` must give the same picture for the same second, in any order. No `Math.random`, no `Date`, no state carried from frame to frame. Use `U.n1`, `U.rng`, `RIG.springs`.
- Feet are planted by the rig; the body rides on them. Weight goes down before it goes up.
- Nothing moves alone: head leads or eyes lead, then chest, then hands, then cloth and hair, each a little late.
- Every shot has at least two live things besides the hero (snow, breath, dust, grass, a swinging lamp).
- Eyes blink (never on a cut), look at something, and change expression once in the film.
- The camera moves slowly and for a reason, eases in and out, and never stops dead.

## The loop: look, name the worst thing, fix it

Early frames always look worse than you think. Judge them as a stranger would, not as their maker.

1. **Shape** `film.mjs orbit 0 40 90 180 --at x,y,z --dist d`: does the silhouette read in one glance? Is any part missing, floating, or cut through another?
2. **Frames** `film.mjs preview` with 2 times per shot, then Read `preview/sheet.png` and the single frames. Write down the single worst thing in the whole sheet. Fix that first. Look again.
3. **Motion** `film.mjs strip <from> <to> 0.1` for the main action, once per shot that has one: sliding feet, stiff arms, cloth through legs, jumps.
4. **Detail** `film.mjs full` on the face shot, and `film.mjs crop` on eyes, hands and feet.
5. `film.mjs check`: must say the picture is the same every time, and show no warnings you cannot explain.

Repeat review after material changes. Stop once these checks pass or the agreed review budget runs out.
- [ ] The idea is clear with the sound off, from any single frame of shot 1.
- [ ] The hero is appealing: a clear silhouette, living eyes, nothing uncanny. If the design itself is dull, redesign it. That is allowed and usually worth it.
- [ ] Key light, cold edge, shadow and depth are all visible in every shot, and nothing important sits in the dark or is cut by the frame. In the wide, the light has a place where it is strongest and a place where it ends.
- [ ] No holes, no floating parts, no intersections, no bare flat areas larger than a third of the frame.
- [ ] The three shots look clearly different from each other.
- [ ] The action reads: beginning, middle, settled end.

If a check fails, describe the issue and mark the export as a draft. Change numbers in small sets, but when something is wrong in kind (wrong shape, dull light, wrong framing), rewrite that piece rather than nudging it.

After the export, look once at the finished film: `film.mjs look` makes a sheet from the MP4. If anything is broken, fix it and export again.

## Sound

`sound.json` is a list of times and sounds; everything is synthesised, no samples. Every visible contact gets a sound at its exact time (walk contacts come from `walk.steps(a, b)`; work them out as `t0 + i * step`). One quiet bed runs under the whole film. Far shots are quieter, with `"far"`. The overall level is set for you, so only the balance matters. No music. The list of sounds is in `references/kit.md`.


## Source files

<details>
<summary>kit/engine/camera.js</summary>

``````js
'use strict';
/* The film camera. Every finished frame is the average of many complete renders, each with its own point on the lens,
   its own moment inside the shutter, its own spot on the moon, the flame and the sky. That gives true depth of field,
   motion blur, soft shadows, sky occlusion and hair-fine edges, all from the same simple renderer. */
(function () {
  const G = window.G, U = window.U, F = window.F = { items: [], sprites: [], NS: 32 };
  const okN = n => { n = Math.max(1, Math.round(n)); while (n > 6 && (n % 7 === 0 || n % 13 === 0 || n % 19 === 0)) n++; return n; }; // the sampling patterns below need a count that shares no factor with 7, 13 or 19
  const W = 1080, H = 1920; F.W = W; F.H = H;
  const LS = 1024, MS = 2048, DS = 1024, FS_ = 4096;
  const FACES = [[[0, 0, 1], [0, 1, 0], [1, 0, 0]], [[0, 0, 1], [0, 1, 0], [-1, 0, 0]], [[1, 0, 0], [0, 0, 1], [0, 1, 0]], [[1, 0, 0], [0, 0, 1], [0, -1, 0]], [[1, 0, 0], [0, 1, 0], [0, 0, 1]], [[1, 0, 0], [0, 1, 0], [0, 0, -1]]];
  let gl, ubo, ubuf, stride, slices = 10, P = {}, T = {}, B = {}, black;

  F.init = function () {
    gl = G.gl;
    T.moon = G.tex(MS, MS, { f: 'depth32f' }); B.moon = G.fbo([], T.moon);
    T.dome = G.tex(DS, DS, { f: 'depth32f' }); B.dome = G.fbo([], T.dome);
    T.far = G.tex(FS_, FS_, { f: 'depth32f' }); B.far = G.fbo([], T.far);
    T.lamp = G.tex(LS * 3, LS * 2, { f: 'depth32f' }); B.lamp = G.fbo([], T.lamp);
    G.globals.tMoon = T.moon; G.globals.tDome = T.dome; G.globals.tFar = T.far; G.globals.tLamp = T.lamp;
    T.a = G.tex(W, H, { linear: false }); T.ad = G.tex(W, H, { f: 'depth32f' }); B.a = G.fbo([T.a], T.ad);
    T.b = G.tex(W, H, {}); B.b = G.fbo([T.b]);
    T.acc = G.tex(W, H, { f: 'rgba32f', linear: false }); B.acc = G.fbo([T.acc]);
    T.res = G.tex(W, H, {}); B.res = G.fbo([T.res]);
    T.bl = []; B.bl = []; T.bu = []; B.bu = []; let w = W, h = H;
    for (let i = 0; i < 7; i++) { w = Math.max(2, Math.round(w / 2)); h = Math.max(2, Math.round(h / 2)); T.bl.push(G.tex(w, h, {})); B.bl.push(G.fbo([T.bl[i]])); T.bu.push(G.tex(w, h, {})); B.bu.push(G.fbo([T.bu[i]])); }
    ubo = gl.createBuffer(); const al = gl.getParameter(gl.UNIFORM_BUFFER_OFFSET_ALIGNMENT); stride = Math.ceil(G.frameSize * 4 / al) * al / 4;
    ubuf = new Float32Array(stride * slices); gl.bindBuffer(gl.UNIFORM_BUFFER, ubo); gl.bufferData(gl.UNIFORM_BUFFER, ubuf.byteLength, gl.DYNAMIC_DRAW);

    P.mist = G.prog('mist', G.FS, `#include <frame>
#include <util>
#include <rand>
#include <noise>
#include <shadow>
#include <mist>
uniform sampler2D tCol,tDep;uniform vec4 cam;uniform vec4 nf;uniform vec4 moonDisc;uniform vec4 lampMist;out vec4 o;
void main(){
  ivec2 px=ivec2(gl_FragCoord.xy);vec3 c=texelFetch(tCol,px,0).rgb;float z=texelFetch(tDep,px,0).r;
  vec2 q=(gl_FragCoord.xy/vec2(${W}.,${H}.)*2.-1.-cam.zw)*cam.xy;vec3 r=uCamF.xyz+uCamR.xyz*q.x+uCamU.xyz*q.y;float rl=length(r);vec3 d=r/rl;
  float ze=nf.x*nf.y/(nf.y-z*(nf.y-nf.x));float s=ze*rl;bool sky=z>=1.;
  if(sky){ s=90.;
    float y=d.y;c=mix(uFogB.rgb*.8,uAmbUp.rgb*1.5,smoothstep(-.02,.75,y));
    float m=dot(d,uDiscDir.xyz);float an=acos(clamp(m,-1.,1.));
    float disc=smoothstep(moonDisc.x*1.16,moonDisc.x*.74,an)*(.70+.30*sqrt(max(1.-an*an/(moonDisc.x*moonDisc.x*1.3),0.))); // a soft edge: we see it through mist
    vec3 mn=normalize(cross(uDiscDir.xyz,vec3(0,1,0)));vec2 mp=vec2(dot(d,mn),dot(d,cross(mn,uDiscDir.xyz)))/moonDisc.x;
    float sea=fbm3(vec3(mp*1.7+4.,2.))*.5+.5;c+=uMoonCol.rgb*moonDisc.y*disc*(.58+.42*smoothstep(.34,.66,sea));
    c+=uMoonCol.rgb*moonDisc.z*(exp(-an*9.)+.35*exp(-an*3.));
    vec3 sp=floor(d*260.);float sr=h21(sp.xy+sp.z*17.);vec3 sc=(sp+.5)/260.;float st=smoothstep(.0032,.0,length(d-normalize(sc)*1.))*step(.9972,sr);
    c+=vec3(.75,.85,1.)*st*moonDisc.w*smoothstep(.12,.5,y)*(.4+.6*h11(sr*991.));
  }
  float rn=fract(ign(gl_FragCoord.xy)+uTim.w*.37);float u=(uTim.y+rn)/uTim.z;
  float tau=mistTau(uEye.xyz,d,s),Tr=exp(-tau);
  float sg=tau/s;float ts=-log(1.-u*(1.-Tr))/max(sg,1e-5);ts=min(ts,s);vec3 ps=uEye.xyz+d*ts;
  float wv=n3l(vec3(ps.x*.28+uTim.x*.05,ps.y*.55,ps.z*.28-uTim.x*.03),0.).x+.5*n3l(vec3(ps.x*.7,ps.y*1.1,ps.z*.7+uTim.x*.05)+7.,0.).y;
  vec2 j=shJ();float sh=moonTh(ps,vec3(0.),j)>.0?0.:1.;
  vec3 ins=mistCol(d)*(1.-Tr)*(1.+uFogA.w*wv);float mo=pow(max(dot(d,uDiscDir.xyz),0.),3.);ins*=mix(1.,.45+.9*sh,mo*.8+.1);
  c=c*Tr+ins;
  // lamp glow in the mist: equiangular sampling along the ray, shadowed by the figure
  vec3 lp=uLampPos.xyz-uEye.xyz;float t0=dot(lp,d);float D=max(length(lp-d*t0),.02);
  float ta=atan(-t0,D),tb=atan(s-t0,D);float th=mix(ta,tb,fract(u*7.+rn*3.7));float tt=clamp(D*tan(th)+t0,0.,s);
  float lv=lampTh(uEye.xyz+d*tt,vec3(0.),j)>.015?0.:1.;
  float near=smoothstep(.25,1.1,tt);
  c+=uLampCol.rgb*lampMist.x*(tb-ta)/(D+lampMist.y)*lv*near*exp(-mistTau(uEye.xyz,d,tt));
  o=vec4(c,1.);
}`, ['WORLD']);
    P.acc =G.prog('acc', G.FS, `#include <frame>
uniform sampler2D tCol,tDep;uniform vec4 nf;uniform float cocK;out vec4 o;
void main(){ivec2 px=ivec2(gl_FragCoord.xy);vec3 c=texelFetch(tCol,px,0).rgb;c=min(max(c,vec3(0.)),vec3(140.));if(any(isnan(c)))c=vec3(0.);
float z=texelFetch(tDep,px,0).r;float ze=nf.x*nf.y/(nf.y-z*(nf.y-nf.x));o=vec4(c,min(abs(ze-uFoc.x)/ze*cocK,120.));}`);
    P.res = G.prog('res', G.FS, `#include <rand>
uniform sampler2D tAcc;uniform float n;out vec4 o;
void main(){ivec2 p=ivec2(gl_FragCoord.xy);vec4 c=texelFetch(tAcc,p,0)/n;float R=min(c.a*mix(.56,.36,smoothstep(8.,30.,c.a)),18.);
if(R<.7){o=c;return;}vec4 s=vec4(c.rgb,1.)*1.;float a0=ign(gl_FragCoord.xy)*6.283;
for(int i=1;i<28;i++){float r=sqrt(float(i)/28.)*R,a=float(i)*2.39996+a0;ivec2 q=clamp(p+ivec2(round(vec2(cos(a),sin(a))*r)),ivec2(0),ivec2(${W - 1},${H - 1}));vec4 t=texelFetch(tAcc,q,0)/n;
float w=smoothstep(.35,.9,min(t.a,60.)/min(c.a,60.));s+=vec4(t.rgb,1.)*w;}o=vec4(s.rgb/s.a,c.a);}`);
    P.down = G.prog('down', G.FS, `uniform sampler2D t;uniform vec2 px;uniform float first;out vec4 o;
vec3 g(vec2 u){vec3 c=min(textureLod(t,u,0.).rgb,vec3(60.));return c;}
void main(){vec2 u=gl_FragCoord.xy*px*2.;vec3 a=g(u+px*vec2(-1,-1))+g(u+px*vec2(1,-1))+g(u+px*vec2(-1,1))+g(u+px*vec2(1,1));
vec3 b=g(u+px*vec2(-2,-2))+g(u+px*vec2(2,-2))+g(u+px*vec2(-2,2))+g(u+px*vec2(2,2));vec3 c=g(u+px*vec2(-2,0))+g(u+px*vec2(2,0))+g(u+px*vec2(0,-2))+g(u+px*vec2(0,2));
o=vec4(a*.125+b*.03125+c*.0625+g(u)*.125,1.);}`);
    P.up = G.prog('up', G.FS, `uniform sampler2D t,s;uniform vec2 px,opx;uniform float k;out vec4 o;
void main(){vec2 u=gl_FragCoord.xy*opx;vec3 c=vec3(0.);for(int y=-1;y<=1;y++)for(int x=-1;x<=1;x++)c+=textureLod(t,u+px*vec2(x,y),0.).rgb*float((2-abs(x))*(2-abs(y)))/16.;
o=vec4(textureLod(s,u,0.).rgb+c*k,1.);}`);
    P.fin = G.prog('finish', G.FS, `#include <util>
#include <rand>
uniform sampler2D tRes,tB0,tB3;uniform vec4 look;uniform vec4 look2;uniform vec4 fade;uniform float fr;out vec4 o;
vec3 aces(vec3 v){v=mat3(.59719,.07600,.02840,.35458,.90834,.13383,.04823,.01566,.83777)*v;vec3 a=v*(v+.0245786)-.000090537,b=v*(.983729*v+.4329510)+.238081;
return mat3(1.60475,-.10208,-.00327,-.53108,1.10813,-.07276,-.07367,-.00605,1.07602)*(a/b);}
void main(){vec2 fc=gl_FragCoord.xy;vec2 u=fc/vec2(${W}.,${H}.);
vec3 c=texelFetch(tRes,ivec2(fc),0).rgb;vec3 b=textureLod(tB0,u,0.).rgb/7.,h=textureLod(tB3,u,0.).rgb/4.;
c=mix(c,b,look.y);c+=h*vec3(1.,.38,.12)*look.z;
c*=look.x;vec2 q=(u-.5)*vec2(.86,1.);float v=1.-look.w*smoothstep(.22,.72,length(q));c*=v;
c=max(c,0.);
vec3 t=sat3(aces(c*1.75));
float l=luma(t);t=mix(vec3(l),t,look2.x);
t=t+look2.y*vec3(-.012,.004,.030)*(1.-smoothstep(0.,.45,l));      // blue breath in the shadows
t=mix(t,t*vec3(1.03,1.,.955),smoothstep(.35,.95,l)*look2.z);
t=pow(sat3(t),vec3(1./2.2));t=mix(t,t*t*(3.-2.*t),.30); // print contrast: true blacks under the mist
float g=0.;for(int i=0;i<3;i++){vec2 s=fc*(i==0?1.:i==1?.62:.41)+fr*vec2(17.3,9.1)+float(i)*37.;vec2 f=fract(s),e=floor(s);f=f*f*(3.-2.*f);
g+=(mix(mix(h21(e),h21(e+vec2(1,0)),f.x),mix(h21(e+vec2(0,1)),h21(e+vec2(1,1)),f.x),f.y)-.5)*(i==0?.5:i==1?.6:.45);}
t+=g*look2.w*(.35+.65*sqrt(max(4.*l*(1.-l),0.))+.2*(1.-l));
t*=fade.x;t+=(h21(fc+fr*3.7)-.5)/255.;o=vec4(t,1.);}`);
  };

  const mat = (r0, r1, r2, r3) => [r0[0], r1[0], r2[0], r3[0], r0[1], r1[1], r2[1], r3[1], r0[2], r1[2], r2[2], r3[2], r0[3], r1[3], r2[3], r3[3]];
  function persp(e, R, Up, Fw, tx, ty, n, f, sx, sy) {
    const A = (f + n) / (f - n), Bz = -2 * f * n / (f - n), d = v => -U.dot(v, e);
    const rx = [0, 1, 2].map(i => R[i] / tx + sx * Fw[i]), ry = [0, 1, 2].map(i => Up[i] / ty + sy * Fw[i]), rz = Fw.map(v => v * A);
    return mat([...rx, d(rx)], [...ry, d(ry)], [...rz, d(rz) + Bz], [...Fw, d(Fw)]);
  }
  function ortho(c, R, Up, Fw, ex, ey, range) { // centred on c, depth from -range/2 to range/2
    const a = R.map(v => v / ex), b = Up.map(v => v / ey), z = Fw.map(v => v * 2 / range);
    return mat([...a, -U.dot(a, c)], [...b, -U.dot(b, c)], [...z, -U.dot(z, c)], [0, 0, 0, 1]);
  }
  F.persp = persp;
  const put = (s, n, v, w) => { const o = s * stride + G.frameOff[n]; for (let i = 0; i < v.length; i++) ubuf[o + i] = v[i]; if (w !== undefined) ubuf[o + v.length] = w; };
  const useSlice = s => gl.bindBufferRange(gl.UNIFORM_BUFFER, 0, ubo, s * stride * 4, G.frameSize * 4);
  const basis = f => { const up = Math.abs(f[1]) > .95 ? [0, 0, 1] : [0, 1, 0]; const R = U.norm(U.cross(f, up)); return [R, U.cross(R, f), f]; };
  F.skyJS = function (d, L) { // must match GLSL skyRad with blur 1-ish: used to weight the dome light
    const s = U.ss(-.4, .95, d[1]), m = Math.max(U.dot(d, L.moonDir), 0), g = .03 * Math.pow(m, 3) + .02 * m * m, k = U.ss(-.2, .2, d[1]);
    return [0, 1, 2].map(i => U.lerp(L.ambDn[i], U.lerp(L.fogB[i] * .75, L.ambUp[i], s) + L.moonCol[i] * g, k));
  };

  /* shot description S(ts): { cam:{eye,at/fwd,fov,focus,lens,roll}, light:{...}, center:[x,y,z], ... } */
  F.render = function (t, opt) {
    const dir = opt.direct, shotId = dir.shotOf(t), N = okN(opt.N || dir.passes(shotId) || F.NS), shutter = (opt.shutter === undefined ? .5 : opt.shutter) / 60;
    gl.disable(gl.BLEND); gl.disable(gl.DEPTH_TEST); G.resetState();
    G.bind(B.acc); gl.clearColor(0, 0, 0, 0); gl.clear(gl.COLOR_BUFFER_BIT);
    const frameSeed = U.fract(t * 60 * .7548776662466927 + .137);
    dir.frame(t, shotId);
    for (let k = 0; k < N; k++) {
      const kp = (k * 13 + 5) % N, kq = (k * 7 + 3) % N, kr = (k * 19 + 11) % N;
      const ts = t + ((kp + .5) / N - .5) * shutter;
      const S = dir.sub(ts, shotId, k, N), C = S.cam, L = S.light;
      // --- lens
      const lr = Math.sqrt((k + .5) / N) * C.lens, la = k * 2.39996323, lx = Math.cos(la) * lr, ly = Math.sin(la) * lr;
      const Fw = C.F, R = C.R, Up = C.U, ty = Math.tan(C.fov * U.D / 2), tx = ty * W / H;
      const eye = U.mad(U.mad(C.eye, R, lx), Up, ly);
      const tent = u => u < .5 ? Math.sqrt(2 * u) - 1 : 1 - Math.sqrt(2 - 2 * u);
      const jx = tent(U.halton(k + 1, 2)) * .85 * 2 / W, jy = tent(U.halton(k + 1, 3)) * .85 * 2 / H;
      const sx = lx / (C.focus * tx) + jx, sy = ly / (C.focus * ty) + jy, nr = C.near || .08, fr = 140;
      put(0, 'VP', persp(eye, R, Up, Fw, tx, ty, nr, fr, sx, sy)); put(0, 'VPc', persp(C.eye, R, Up, Fw, tx, ty, nr, fr, jx, jy));
      put(0, 'Eye', eye, 1); put(0, 'EyeC', C.eye, 1); put(0, 'CamR', R, 2 * tx / W); put(0, 'CamU', Up, S.minPx || .55); put(0, 'CamF', Fw, ty);
      // --- moon, a soft disc
      const mr = Math.sqrt((kq + .5) / N) * L.moonSize, ma = kq * 2.39996, mb = basis(L.moonDir.map(v => -v)), md = U.norm(U.mad(U.mad(L.moonDir, mb[0], Math.cos(ma) * mr), mb[1], Math.sin(ma) * mr));
      const mB = basis(md.map(v => -v)), mE = L.moonFit, mRange = 9;
      const gx = (U.halton(k + 1, 5) - .5) * 6, gy = (U.halton(k + 1, 7) - .5) * 6, shift = (b, tx_) => U.mad(U.mad(S.center, b[0], gx * tx_), b[1], gy * tx_); // the shadow maps slide by a few texels from pass to pass, so their grid averages away
      const moonVP = ortho(shift(mB, 2 * mE / MS), mB[0], mB[1], mB[2], mE, mE, mRange), fB = basis(L.moonDir.map(v => -v)), farVP = ortho(L.farC, fB[0], fB[1], fB[2], L.farE, L.farE, 120);
      // --- dome: one direction of sky (or snow) per pass
      const z = 1 - 2 * (kr + .5) / N, zz = Math.max(z, -1), ph = kr * 2.39996 + .7, rr = Math.sqrt(Math.max(0, 1 - zz * zz)), dd = U.norm([Math.cos(ph) * rr, zz, Math.sin(ph) * rr]);
      const dB = basis(dd.map(v => -v)), dE = L.domeFit, domeVP = ortho(shift(dB, 2 * dE / DS), dB[0], dB[1], dB[2], dE, dE, 9), dc = F.skyJS(dd, L).map(v => v * 4 * Math.PI);
      // --- flame, a small moving ball of light
      const jl = L.lampSize, u1 = (kq + .5) / N, a1 = kp * 2.39996, r1 = Math.sqrt(1 - (1 - 2 * u1) ** 2), lp = [L.lamp[0] + Math.cos(a1) * r1 * jl, L.lamp[1] + (1 - 2 * u1) * jl * 1.6, L.lamp[2] + Math.sin(a1) * r1 * jl], ln = .05, lf = 14;
      // --- light bouncing off the lit snow
      const gY = L.groundY || 0, hh = Math.max(.15, lp[1] - gY - .06), bu = .80 * (kr + .5) / N, br = Math.min(hh * Math.sqrt(1 / ((1 - bu) * (1 - bu)) - 1), 2.2), ba = kr * 2.39996 + 1.3, bp = [lp[0] + Math.cos(ba) * br, gY + .05, lp[2] + Math.sin(ba) * br];
      const setLights = s => {
        put(s, 'MoonVP', moonVP); put(s, 'FarVP', farVP); put(s, 'DomeVP', domeVP);
        put(s, 'MoonDir', md, L.rim || 1); put(s, 'DiscDir', L.discDir, L.halo || 0); put(s, 'MoonCol', L.moonCol, 0); put(s, 'LampPos', lp, ln); put(s, 'LampCol', L.lampCol, lf); put(s, 'DomeDir', dd, 0); put(s, 'DomeCol', dc, 0);
        put(s, 'BncPos', bp, 0); put(s, 'BncCol', L.lampCol.map((v, i) => v * (L.bounceCol || [.5, .5, .5])[i] * 1.6 * L.bounce), 0); put(s, 'AmbUp', L.ambUp, 0); put(s, 'AmbDn', L.ambDn, 0);
        put(s, 'Tim', [ts, k, N, frameSeed]); put(s, 'Foc', [C.focus, C.lens, H / 2 / ty, shotId]); put(s, 'FogA', L.fogA); put(s, 'FogB', L.fogB); put(s, 'FogC', L.fogC);
        put(s, 'Shp', [mRange, 1 / MS, 9, 1 / DS]); put(s, 'Shq', [120, L.farBlur / (2 * L.farE), 1.3 / LS, L.clear || 0]); put(s, 'Eyl', L.eyeLight); put(s, 'Fil', L.fill, 0); put(s, 'FilD', L.fillDir, 0);
      };
      setLights(0);
      const light = (s, vp, e, w, pw) => { put(s, 'VP', vp); put(s, 'VPc', vp); put(s, 'Eye', e, w); put(s, 'EyeC', e, w); put(s, 'CamR', [1, 0, 0], pw); put(s, 'CamU', [0, 1, 0], 1); put(s, 'CamF', [0, 0, 1], 1); put(s, 'Tim', [ts, k, N, frameSeed]); };
      light(1, moonVP, md, 0, 2 * mE / MS); light(2, domeVP, dd, 0, 2 * dE / DS); light(9, farVP, L.moonDir, 0, 2 * L.farE / FS_); put(9, 'Tim', [L.farT || 0, 0, 1, 0]);
      for (let f = 0; f < 6; f++) { const [r, u, fw] = FACES[f]; light(3 + f, persp(lp, r, u, fw, 1 / .97, 1 / .97, ln, lf, 0, 0), lp, 1, 2 / LS); put(3 + f, 'CamF', fw, 1); }
      gl.bindBuffer(gl.UNIFORM_BUFFER, ubo); gl.bufferSubData(gl.UNIFORM_BUFFER, 0, ubuf);

      // --- shadow passes
      gl.enable(gl.DEPTH_TEST); gl.depthFunc(gl.LESS); gl.depthMask(true); gl.disable(gl.BLEND);
      const items = F.items.filter(i => !i.vis || i.vis(shotId, S));
      const drawS = it => { if (!it.sprog) return; const n = it.inst !== undefined ? it.inst(shotId, true) : undefined; if (n === 0) return; G.draw(it.sprog, it.sgeo || it.geo, it.U, n); };
      useSlice(1); G.bind(B.moon); gl.clear(gl.DEPTH_BUFFER_BIT); for (const it of items) if (it.cast.includes('m')) drawS(it);
      useSlice(2); G.bind(B.dome); gl.clear(gl.DEPTH_BUFFER_BIT); for (const it of items) if (it.cast.includes('d')) drawS(it);
      G.bind(B.lamp); gl.clear(gl.DEPTH_BUFFER_BIT);
      for (let f = 0; f < 6; f++) {
        const [r, u, fw] = FACES[f]; let first = true;
        for (const it of items) {
          if (!it.cast.includes('l')) continue; const s = it.bs(), q = U.sub(s, lp), rr2 = s[3] * 1.4143, a = U.dot(q, fw);
          if (a < -s[3] || a + U.dot(q, r) < -rr2 || a - U.dot(q, r) < -rr2 || a + U.dot(q, u) < -rr2 || a - U.dot(q, u) < -rr2) continue;
          if (first) { useSlice(3 + f); gl.viewport((f % 3) * LS, Math.floor(f / 3) * LS, LS, LS); first = false; } drawS(it);
        }
      }
      if (F.farKey !== (S.farKey || shotId)) { // distant scenery does not move enough to matter: its shadow is drawn once per shot
        useSlice(9); G.bind(B.far); gl.clear(gl.DEPTH_BUFFER_BIT); for (const it of items) if (it.cast.includes('f')) drawS(it); F.farKey = S.farKey || shotId;
      }
      // --- picture
      useSlice(0); G.bind(B.a); gl.clearColor(0, 0, 0, 0); gl.clear(gl.COLOR_BUFFER_BIT | gl.DEPTH_BUFFER_BIT);
      for (const it of items) if (it.prog) { const n = it.inst !== undefined ? it.inst(shotId, false) : undefined; if (n === 0) continue; if (it.cull) { gl.enable(gl.CULL_FACE); gl.cullFace(gl.BACK); } G.draw(it.prog, it.geo, it.U, n); if (it.cull) gl.disable(gl.CULL_FACE); }
      gl.disable(gl.DEPTH_TEST); G.bind(B.b);
      const nf = [nr, fr, 0, 0];
      G.full(P.mist, { tCol: T.a, tDep: T.ad, cam: [tx, ty, sx, sy], nf, moonDisc: L.moonDisc, lampMist: L.lampMist });
      gl.enable(gl.BLEND); gl.blendFunc(gl.ONE, gl.ONE_MINUS_SRC_ALPHA); F.nf = nf;
      G.globals.tDep = T.ad; G.globals.nf = nf;
      for (const sp of F.sprites) if (!sp.vis || sp.vis(shotId, S)) { const n = sp.inst ? sp.inst(shotId, false) : undefined; if (n === 0) continue; G.draw(sp.prog, sp.geo, sp.U, n); }
      G.bind(B.acc); gl.blendFunc(gl.ONE, gl.ONE); G.full(P.acc, { tCol: T.b, tDep: T.ad, nf, cocK: C.lens * (H / 2 / ty) / C.focus }); gl.disable(gl.BLEND);
      gl.flush();
    }
    // --- laboratory
    G.bind(B.res); G.full(P.res, { tAcc: T.acc, n: N });
    F.passes = N; let src = T.res; for (let i = 0; i < 7; i++) { G.bind(B.bl[i]); G.full(P.down, { t: src, px: [1 / src.w, 1 / src.h], first: i ? 0 : 1 }); src = T.bl[i]; }
    let up = T.bl[6]; for (let i = 5; i >= 0; i--) { G.bind(B.bu[i]); G.full(P.up, { t: up, s: T.bl[i], px: [1 / up.w, 1 / up.h], opx: [1 / T.bu[i].w, 1 / T.bu[i].h], k: 1 }); up = T.bu[i]; }
    const K = dir.look(t, shotId); G.bind(null); gl.viewport(0, 0, W, H);
    G.full(P.fin, { tRes: T.res, tB0: T.bu[0], tB3: T.bu[2], look: K.look, look2: K.look2, fade: [K.fade === undefined ? 1 : K.fade, 0, 0, 0], fr: Math.round(t * 60) % 997 });
  };
  F.sync = function () { const p = new Uint8Array(4); gl.bindFramebuffer(gl.FRAMEBUFFER, null); gl.readPixels(0, 0, 1, 1, gl.RGBA, gl.UNSIGNED_BYTE, p); };

  // helper: make an item with its colour program and matching depth-only program from one vertex shader
  F.item = function (o) {
    const it = Object.assign({ U: {}, cast: 'mld', bs: () => [0, 0, 0, 100] }, o);
    if (o.vs) { if (o.fs) it.prog = G.prog(o.name, o.vs, o.fs, o.defs); if (it.cast) it.sprog = G.prog(o.name + ':sh', o.vs, o.sfs || 'void main(){}', ['SHADOW'].concat(o.defs || [])); }
    F.items.push(it); return it;
  };
})();

``````

</details>

<details>
<summary>kit/engine/gl.js</summary>

``````js
'use strict';
/* Thin WebGL2 layer: programs with #include, geometry, textures, framebuffers. three.js is used for maths only. */
(function () {
  const G = window.G = { chunks: {}, programs: [], globals: {} };
  let gl, cur = null, curVAO = null;
  const ATTR = { aPos: 0, aNor: 1, aUV: 2, aExt: 3, aI0: 4, aI1: 5, aI2: 6, aI3: 7, aI4: 8, aTan: 9 };

  G.init = function (canvas) {
    gl = G.gl = canvas.getContext('webgl2', { alpha: false, antialias: false, depth: false, stencil: false, preserveDrawingBuffer: true, powerPreference: 'high-performance' });
    if (!gl) throw new Error('WebGL2 is needed');
    for (const e of ['EXT_color_buffer_float', 'EXT_float_blend', 'OES_texture_float_linear', 'KHR_parallel_shader_compile']) gl.getExtension(e);
    G.anisoExt = gl.getExtension('EXT_texture_filter_anisotropic');
    gl.pixelStorei(gl.UNPACK_ALIGNMENT, 1);
    G.FMT = {
      rgba32f: [gl.RGBA32F, gl.RGBA, gl.FLOAT], rgba16f: [gl.RGBA16F, gl.RGBA, gl.FLOAT], rg16f: [gl.RG16F, gl.RG, gl.FLOAT],
      r32f: [gl.R32F, gl.RED, gl.FLOAT], r16f: [gl.R16F, gl.RED, gl.FLOAT], rgba8: [gl.RGBA8, gl.RGBA, gl.UNSIGNED_BYTE],
      r11f: [gl.R11F_G11F_B10F, gl.RGB, gl.FLOAT],
      depth32f: [gl.DEPTH_COMPONENT32F, gl.DEPTH_COMPONENT, gl.FLOAT], depth24: [gl.DEPTH_COMPONENT24, gl.DEPTH_COMPONENT, gl.UNSIGNED_INT]
    };
    G.emptyVAO = gl.createVertexArray();
  };

  function expand(src, depth) {
    if (depth > 8) throw new Error('include loop');
    return src.replace(/#include <(\w+)>/g, (_, n) => { if (!(n in G.chunks)) throw new Error('no chunk ' + n); return expand(G.chunks[n], (depth || 0) + 1); });
  }
  function comp(type, src) { const s = gl.createShader(type); gl.shaderSource(s, src); gl.compileShader(s); return s; }

  const cache = new Map();
  G.prog = function (name, vs, fs, defs) {
    const key = vs + '|' + fs + '|' + (defs || []).join(); if (cache.has(key)) return cache.get(key);
    const P = build(name, vs, fs, defs); cache.set(key, P); return P;
  };
  function build(name, vs, fs, defs) {
    const head = '#version 300 es\nprecision highp float;precision highp int;precision highp sampler2D;precision highp sampler3D;\n' + (defs || []).map(d => '#define ' + d + '\n').join('');
    const P = { name, p: gl.createProgram(), ready: false, vsrc: head + expand(vs), fsrc: head + expand(fs) };
    P.v = comp(gl.VERTEX_SHADER, P.vsrc); P.f = comp(gl.FRAGMENT_SHADER, P.fsrc);
    gl.attachShader(P.p, P.v); gl.attachShader(P.p, P.f);
    for (const a in ATTR) gl.bindAttribLocation(P.p, ATTR[a], a);
    gl.linkProgram(P.p); G.programs.push(P); return P;
  }
  const SAMPLERS = () => [gl.SAMPLER_2D, gl.SAMPLER_3D, gl.SAMPLER_2D_ARRAY, gl.SAMPLER_CUBE, gl.INT_SAMPLER_2D, gl.UNSIGNED_INT_SAMPLER_2D];
  function annotate(src, log) {
    const L = src.split('\n'), out = []; const re = /ERROR: \d+:(\d+)/g; let m; const seen = {};
    while ((m = re.exec(log)) && out.length < 6) { const n = +m[1]; if (seen[n]) continue; seen[n] = 1; out.push(n + '| ' + (L[n - 1] || '').slice(0, 160)); }
    return log.slice(0, 500) + '\n' + out.join('\n');
  }
  G.finish = function (P) {
    if (P.ready) return P;
    if (!gl.getProgramParameter(P.p, gl.LINK_STATUS)) {
      let m = 'PROGRAM ' + P.name + ': ' + (gl.getProgramInfoLog(P.p) || '').slice(0, 300);
      if (!gl.getShaderParameter(P.v, gl.COMPILE_STATUS)) m += '\nVERT ' + annotate(P.vsrc, gl.getShaderInfoLog(P.v) || '');
      if (!gl.getShaderParameter(P.f, gl.COMPILE_STATUS)) m += '\nFRAG ' + annotate(P.fsrc, gl.getShaderInfoLog(P.f) || '');
      throw new Error(m);
    }
    gl.useProgram(P.p); cur = P; P.u = []; let unit = 0; const S = SAMPLERS();
    const n = gl.getProgramParameter(P.p, gl.ACTIVE_UNIFORMS);
    for (let i = 0; i < n; i++) {
      const info = gl.getActiveUniform(P.p, i), loc = gl.getUniformLocation(P.p, info.name); if (!loc) continue;
      const e = { name: info.name.replace(/\[0\]$/, ''), loc, type: info.type, size: info.size, unit: -1 };
      if (S.includes(info.type)) { e.unit = unit; gl.uniform1i(loc, unit); unit++; }
      P.u.push(e);
    }
    if (unit > 16) throw new Error(P.name + ' uses ' + unit + ' textures');
    const bi = gl.getUniformBlockIndex(P.p, 'Frame'); if (bi !== gl.INVALID_INDEX) gl.uniformBlockBinding(P.p, bi, 0);
    P.ready = true; delete P.vsrc; delete P.fsrc; return P;
  };
  G.finishAll = () => { for (const P of G.programs) G.finish(P); };

  const tmp3 = new Float32Array(3), tmp4 = new Float32Array(4);
  function setU(e, v) {
    const t = e.type;
    if (e.unit >= 0) { gl.activeTexture(gl.TEXTURE0 + e.unit); gl.bindTexture(v.target, v.id); return; }
    if (t === gl.FLOAT) { e.size > 1 ? gl.uniform1fv(e.loc, v) : gl.uniform1f(e.loc, v); }
    else if (t === gl.FLOAT_VEC3) { if (v.isVector3) { tmp3[0] = v.x; tmp3[1] = v.y; tmp3[2] = v.z; gl.uniform3fv(e.loc, tmp3); } else gl.uniform3fv(e.loc, v); }
    else if (t === gl.FLOAT_VEC4) { gl.uniform4fv(e.loc, v); }
    else if (t === gl.FLOAT_VEC2) gl.uniform2fv(e.loc, v);
    else if (t === gl.FLOAT_MAT4) gl.uniformMatrix4fv(e.loc, false, v.elements || v);
    else if (t === gl.FLOAT_MAT3) gl.uniformMatrix3fv(e.loc, false, v.elements || v);
    else if (t === gl.INT || t === gl.BOOL) gl.uniform1i(e.loc, v);
    else throw new Error('uniform type ' + e.name);
  }
  G.use = function (P, U) {
    if (!P.ready) G.finish(P);
    if (cur !== P) { gl.useProgram(P.p); cur = P; }
    for (const e of P.u) {
      let v = U && U[e.name]; if (v === undefined) v = G.globals[e.name];
      if (v === undefined || v === null) throw new Error('uniform ' + e.name + ' missing in ' + P.name);
      setU(e, v);
    }
  };
  G.geo = function (d) {
    const vao = gl.createVertexArray(); gl.bindVertexArray(vao); curVAO = vao; const o = { vao, inst: d.inst || 0, mode: d.mode === undefined ? gl.TRIANGLES : d.mode, bufs: {} };
    for (const k in d.attrs) {
      const [data, size, div] = d.attrs[k], b = gl.createBuffer(), l = ATTR[k];
      gl.bindBuffer(gl.ARRAY_BUFFER, b); gl.bufferData(gl.ARRAY_BUFFER, data, gl.STATIC_DRAW);
      gl.enableVertexAttribArray(l); gl.vertexAttribPointer(l, size, gl.FLOAT, false, 0, 0); if (div) gl.vertexAttribDivisor(l, div);
      o.bufs[k] = b; if (d.count === undefined && !div && !d.index) o.count = data.length / size;
    }
    if (d.index) { const b = gl.createBuffer(); gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER, b); gl.bufferData(gl.ELEMENT_ARRAY_BUFFER, d.index, gl.STATIC_DRAW); o.index = true; o.count = d.index.length; o.itype = d.index instanceof Uint16Array ? gl.UNSIGNED_SHORT : gl.UNSIGNED_INT; }
    if (d.count !== undefined) o.count = d.count;
    gl.bindVertexArray(null); curVAO = null; return o;
  };
  G.draw = function (P, geo, U, inst) {
    G.use(P, U);
    if (curVAO !== geo.vao) { gl.bindVertexArray(geo.vao); curVAO = geo.vao; }
    const n = inst === undefined ? geo.inst : Math.min(inst, geo.inst || inst);
    if (geo.index) n ? gl.drawElementsInstanced(geo.mode, geo.count, geo.itype, 0, n) : gl.drawElements(geo.mode, geo.count, geo.itype, 0);
    else n ? gl.drawArraysInstanced(geo.mode, 0, geo.count, n) : gl.drawArrays(geo.mode, 0, geo.count);
  };
  G.full = function (P, U) { G.use(P, U); gl.bindVertexArray(G.emptyVAO); curVAO = G.emptyVAO; gl.drawArrays(gl.TRIANGLES, 0, 3); };
  G.resetState = () => { cur = null; curVAO = null; };

  G.tex = function (w, h, o) {
    o = o || {}; const f = G.FMT[o.f || 'rgba16f'], id = gl.createTexture(), T = { id, target: gl.TEXTURE_2D, w, h, f };
    gl.activeTexture(gl.TEXTURE15); gl.bindTexture(gl.TEXTURE_2D, id);
    const levels = o.mips ? Math.floor(Math.log2(Math.max(w, h))) + 1 : 1; T.levels = levels;
    gl.texStorage2D(gl.TEXTURE_2D, levels, f[0], w, h);
    if (o.data) gl.texSubImage2D(gl.TEXTURE_2D, 0, 0, 0, w, h, f[1], f[2], o.data);
    const lin = o.linear !== false && !(o.f || '').startsWith('depth');
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, lin ? gl.LINEAR : gl.NEAREST);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, o.mips ? gl.LINEAR_MIPMAP_LINEAR : (lin ? gl.LINEAR : gl.NEAREST));
    const wr = o.repeat ? gl.REPEAT : gl.CLAMP_TO_EDGE;
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, o.repeatX ? gl.REPEAT : wr); gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, wr);
    if (o.aniso && G.anisoExt) gl.texParameterf(gl.TEXTURE_2D, G.anisoExt.TEXTURE_MAX_ANISOTROPY_EXT, o.aniso);
    if (o.mips && o.data) gl.generateMipmap(gl.TEXTURE_2D);
    return T;
  };
  G.upd = function (T, data, x, y, w, h) {
    gl.activeTexture(gl.TEXTURE15); gl.bindTexture(gl.TEXTURE_2D, T.id);
    gl.texSubImage2D(gl.TEXTURE_2D, 0, x || 0, y || 0, w || T.w, h || T.h, T.f[1], T.f[2], data);
  };
  G.mips = T => { gl.activeTexture(gl.TEXTURE15); gl.bindTexture(T.target, T.id); gl.generateMipmap(T.target); };
  G.tex3 = function (n, o) {
    o = o || {}; const f = G.FMT[o.f || 'rgba16f'], id = gl.createTexture();
    gl.activeTexture(gl.TEXTURE15); gl.bindTexture(gl.TEXTURE_3D, id);
    const levels = o.mips ? Math.floor(Math.log2(n)) + 1 : 1; gl.texStorage3D(gl.TEXTURE_3D, levels, f[0], n, n, n);
    gl.texParameteri(gl.TEXTURE_3D, gl.TEXTURE_MAG_FILTER, gl.LINEAR); gl.texParameteri(gl.TEXTURE_3D, gl.TEXTURE_MIN_FILTER, o.mips ? gl.LINEAR_MIPMAP_LINEAR : gl.LINEAR);
    for (const a of ['S', 'T', 'R']) gl.texParameteri(gl.TEXTURE_3D, gl['TEXTURE_WRAP_' + a], gl.REPEAT);
    return { id, target: gl.TEXTURE_3D, w: n, h: n, d: n, f, levels };
  };
  G.fbo = function (cols, depth) {
    const id = gl.createFramebuffer(); gl.bindFramebuffer(gl.FRAMEBUFFER, id);
    (cols || []).forEach((c, i) => gl.framebufferTexture2D(gl.FRAMEBUFFER, gl.COLOR_ATTACHMENT0 + i, gl.TEXTURE_2D, c.id, 0));
    if (depth) gl.framebufferTexture2D(gl.FRAMEBUFFER, gl.DEPTH_ATTACHMENT, gl.TEXTURE_2D, depth.id, 0);
    if (cols && cols.length) gl.drawBuffers(cols.map((_, i) => gl.COLOR_ATTACHMENT0 + i)); else { gl.drawBuffers([gl.NONE]); gl.readBuffer(gl.NONE); }
    const st = gl.checkFramebufferStatus(gl.FRAMEBUFFER); if (st !== gl.FRAMEBUFFER_COMPLETE) throw new Error('fbo ' + st);
    const r = (cols && cols[0]) || depth; gl.bindFramebuffer(gl.FRAMEBUFFER, null);
    return { id, w: r.w, h: r.h, cols, depth };
  };
  G.bind = function (F, x, y, w, h) {
    gl.bindFramebuffer(gl.FRAMEBUFFER, F ? F.id : null);
    gl.viewport(x || 0, y || 0, w || (F ? F.w : gl.canvas.width), h || (F ? F.h : gl.canvas.height));
  };
  G.read = function (F, att, w, h) {
    gl.bindFramebuffer(gl.FRAMEBUFFER, F.id); gl.readBuffer(gl.COLOR_ATTACHMENT0 + (att || 0)); const a = new Float32Array(w * h * 4);
    gl.readPixels(0, 0, w, h, gl.RGBA, gl.FLOAT, a); return a;
  };
  G.FS = `void main(){vec2 p=vec2(gl_VertexID==1?3.:-1.,gl_VertexID==2?3.:-1.);gl_Position=vec4(p,1.,1.);}`;
})();

``````

</details>

<details>
<summary>kit/engine/glsl.js</summary>

``````js
'use strict';
/* Shared GLSL: one uniform block for the whole frame, noise, sculpting primitives, lights, materials, hair, mist. */
(function () {
  const G = window.G, C = G.chunks;
  // ---- the frame block, one source for JS and GLSL
  const L = [['VP', 'mat4'], ['VPc', 'mat4'], ['MoonVP', 'mat4'], ['FarVP', 'mat4'], ['DomeVP', 'mat4'],
  ['Eye', 'vec4'], ['EyeC', 'vec4'], ['CamR', 'vec4'], ['CamU', 'vec4'], ['CamF', 'vec4'],
  ['MoonDir', 'vec4'], ['DiscDir', 'vec4'], ['MoonCol', 'vec4'], ['LampPos', 'vec4'], ['LampCol', 'vec4'], ['DomeDir', 'vec4'], ['DomeCol', 'vec4'],
  ['BncPos', 'vec4'], ['BncCol', 'vec4'], ['AmbUp', 'vec4'], ['AmbDn', 'vec4'],
  ['Tim', 'vec4'], ['Foc', 'vec4'], ['FogA', 'vec4'], ['FogB', 'vec4'], ['FogC', 'vec4'], ['Shp', 'vec4'], ['Shq', 'vec4'], ['Eyl', 'vec4'], ['Fil', 'vec4'], ['FilD', 'vec4']];
  G.frameOff = {}; let o = 0; for (const [n, t] of L) { G.frameOff[n] = o; o += t === 'mat4' ? 16 : 4; } G.frameSize = o;
  C.frame = 'layout(std140) uniform Frame {\n' + L.map(([n, t]) => `  ${t} u${n};`).join('\n') + '\n};\n';
  /* Eye.xyz + w(1 persp, 0 ortho: xyz = direction towards viewer)   CamR.w = world size of one pixel at distance 1
     CamU.w = min strand width in px     Tim = time, k, N, seed      Foc = focus dist, lens radius, focal px, shot
     Shp = moon range, moon texel, dome range, dome texel            Shq = far range, far blur uv, lamp blur, unused
     Eyl = eye-light direction + strength            Fil = fill card colour, FilD = its direction */

  C.rand = `
float h11(float p){p=fract(p*.1031);p*=p+33.33;p*=p+p;return fract(p);}
float h21(vec2 p){vec3 q=fract(vec3(p.xyx)*.1031);q+=dot(q,q.yzx+33.33);return fract((q.x+q.y)*q.z);}
vec2 h22(vec2 p){vec3 q=fract(vec3(p.xyx)*vec3(.1031,.1030,.0973));q+=dot(q,q.yzx+33.33);return fract((q.xx+q.yz)*q.zy);}
vec3 h23(vec2 p){vec3 q=fract(vec3(p.xyx)*vec3(.1031,.1030,.0973));q+=dot(q,q.yxz+33.33);return fract((q.xxy+q.yzz)*q.zyx);}
vec3 h33(vec3 p){p=fract(p*vec3(.1031,.1030,.0973));p+=dot(p,p.yxz+33.33);return fract((p.xxy+p.yxx)*p.zyx);}
vec3 h13(float p){vec3 q=fract(vec3(p)*vec3(.1031,.1030,.0973));q+=dot(q,q.yzx+33.33);return fract((q.xxy+q.yzz)*q.zyx);}
float ign(vec2 p){return fract(52.9829189*fract(dot(p,vec2(.06711056,.00583715))));}
`;
  // uN3: 128^3 RGBA gradient noise, 16 cells per tile. n3(p) has features about 1 unit in size, range about -1..1
  C.noise = `
uniform sampler3D uN3;
vec4 n3(vec3 p){return texture(uN3,p/16.);}
vec4 n3l(vec3 p,float l){return textureLod(uN3,p/16.,l);}
float fbm(vec3 p){return n3(p).x*.5+n3(p*2.03+3.1).y*.25+n3(p*4.07+1.7).z*.125+n3(p*8.13+5.2).w*.0625;}
float fbm3(vec3 p){return n3(p).x*.55+n3(p*2.03+3.1).y*.3+n3(p*4.07+1.7).z*.15;}
`;
  C.noiseV = C.noise.replace(/texture\(uN3,p\/16\.\)/, 'textureLod(uN3,p/16.,0.)');

  C.sdf = `
float smin(float a,float b,float k){float h=max(k-abs(a-b),0.)/k;return min(a,b)-h*h*h*k*(1./6.);}
float smax(float a,float b,float k){return -smin(-a,-b,k);}
float sph(vec3 p,vec3 c,float r){return length(p-c)-r;}
float ell(vec3 p,vec3 c,vec3 r){p-=c;float k0=length(p/r),k1=length(p/(r*r));return k0<1e-4?-min(r.x,min(r.y,r.z)):k0*(k0-1.)/k1;}
float cap(vec3 p,vec3 a,vec3 b,float r){vec3 q=p-a,d=b-a;float h=clamp(dot(q,d)/dot(d,d),0.,1.);return length(q-d*h)-r;}
float cone(vec3 p,vec3 a,vec3 b,float r1,float r2){vec3 q=p-a,d=b-a;float h=clamp(dot(q,d)/dot(d,d),0.,1.);return length(q-d*h)-mix(r1,r2,h);}
float rbox(vec3 p,vec3 b,float r){vec3 q=abs(p)-b+r;return length(max(q,0.))+min(max(q.x,max(q.y,q.z)),0.)-r;}
float box2(vec2 p,vec2 b,float r){vec2 q=abs(p)-b+r;return length(max(q,0.))+min(max(q.x,q.y),0.)-r;}
mat2 r2(float a){float c=cos(a),s=sin(a);return mat2(c,-s,s,c);}
`;
  C.shapes = C.sdf; // the same, for shaders that already have util
  C.sdf += `#define PI 3.14159265
#define TAU 6.2831853
float g1(float x,float w){return exp(-x*x/(w*w));}
float sat(float x){return clamp(x,0.,1.);}
`;
  C.util = `
#define PI 3.14159265
#define TAU 6.2831853
float sat(float x){return clamp(x,0.,1.);}
vec3 sat3(vec3 x){return clamp(x,0.,1.);}
float sq(float x){return x*x;}
float g1(float x,float w){return exp(-x*x/(w*w));}
float luma(vec3 c){return dot(c,vec3(.2126,.7152,.0722));}
vec3 rotAx(vec3 v,vec3 k,float a){float c=cos(a),s=sin(a);return v*c+cross(k,v)*s+k*dot(k,v)*(1.-c);}
`;
  // sky seen by reflections and by the dome light: mist at the horizon, deep blue above, a glow round the moon, snow below
  C.sky = `
vec3 skyRad(vec3 d,float blur){
  vec3 up=mix(uFogB.rgb*.75,uAmbUp.rgb,smoothstep(-.1-.3*blur,.55+.4*blur,d.y));
  float m=max(dot(d,uMoonDir.xyz),0.);
  up+=uMoonCol.rgb*(mix(.10,.025,blur)*pow(m,mix(60.,4.,blur))+.02*m*m);
  return mix(uAmbDn.rgb,up,smoothstep(-.06-.35*blur,.06+.35*blur,d.y));
}
`;
  C.shadow = `
uniform sampler2D tMoon,tFar,tLamp,tDome;
vec2 shJ(){float a=TAU*fract(ign(gl_FragCoord.xy)+uTim.y*.61803399+uTim.w);float r=sqrt(fract(h21(gl_FragCoord.xy+uTim.w*91.)+uTim.y*.75487767));return vec2(cos(a),sin(a))*r;}
// all return the thickness of matter (metres) between the light and P, 0 when lit
float moonTh(vec3 P,vec3 N,vec2 j){
  float th=0.;vec4 q=uMoonVP*vec4(P+N*.004,1.);
  if(max(abs(q.x),abs(q.y))<.985){vec3 u=q.xyz*.5+.5;float d=texture(tMoon,u.xy+j*.45*uShp.y).r;if(d<1.)th=max((u.z-d)*uShp.x,0.);}
#ifdef WORLD // the set stands in the shadow of the trees; the figure has a rim light of its own, as on any film stage
  vec4 f=uFarVP*vec4(P+N*.03,1.);
  if(max(abs(f.x),abs(f.y))<.99){vec3 u=f.xyz*.5+.5;float d=texture(tFar,u.xy+j*uShq.y).r;if(d<1.){float t2=(u.z-d)*uShq.x;if(t2>.10)th=max(th,t2);}}
#endif
  return th;
}
#ifdef WORLD
#define MOONC uMoonCol.rgb
#else
#define MOONC (uMoonCol.rgb*uMoonDir.w)
#endif
float domeTh(vec3 P,vec3 N,vec2 j){
  vec4 q=uDomeVP*vec4(P+N*.006,1.);if(max(abs(q.x),abs(q.y))>.985)return 0.;
  vec3 u=q.xyz*.5+.5;float d=texture(tDome,u.xy+j*1.2*uShp.w).r;return d<1.?max((u.z-d)*uShp.z,0.):0.;
}
float lampTh(vec3 P,vec3 N,vec2 j){
  vec3 d=P+N*.004-uLampPos.xyz,a=abs(d);float ma;vec2 uv;float f;
  if(a.x>=a.y&&a.x>=a.z){ma=a.x;f=d.x>0.?0.:1.;uv=d.zy;}
  else if(a.y>=a.z){ma=a.y;f=d.y>0.?2.:3.;uv=d.xz;}
  else{ma=a.z;f=d.z>0.?4.:5.;uv=d.xy;}
  vec2 t=clamp(uv/ma*.97*.5+.5+j*uShq.z,.002,.998);
  float z=texture(tLamp,(t+vec2(mod(f,3.),floor(f/3.)))/vec2(3.,2.)).r;if(z>=1.)return 0.;
  float n=uLampPos.w,fr=uLampCol.w;return max(ma-n*fr/(fr-z*(fr-n)),0.);
}
`;
  C.brdf = `
struct Mat{vec3 alb;float rough;vec3 f0;vec3 wrap;vec3 tr;vec3 sheen;float sheenR;float coat;float coatR;float ao;float env;vec3 emit;};
Mat matDef(){return Mat(vec3(.5),.6,vec3(.04),vec3(0.),vec3(1e5),vec3(0.),.4,0.,.15,1.,1.,vec3(0.));}
float dGGX(float nh,float a){float a2=a*a,d=nh*nh*(a2-1.)+1.;return a2/(PI*d*d);}
float vSm(float nl,float nv,float a){float a2=a*a;return .5/(nl*sqrt(nv*nv*(1.-a2)+a2)+nv*sqrt(nl*nl*(1.-a2)+a2)+1e-5);}
vec3 fSch(vec3 f0,float vh){return f0+(1.-f0)*pow(1.-vh,5.);}
vec3 wrapD(float nl,vec3 w){return max(vec3(nl)+w,0.)/((1.+w)*(1.+w));}
vec3 brdfL(Mat m,vec3 N,vec3 V,vec3 L,float sz){ // times irradiance
  float nl=dot(N,L);vec3 H=normalize(L+V);float nh=sat(dot(N,H)),vh=sat(dot(V,H)),nv=max(dot(N,V),.02),nlc=sat(nl);
  float a=sat(m.rough*m.rough+sz);vec3 F=fSch(m.f0,vh);
  vec3 r=m.alb*wrapD(nl,m.wrap)/PI*(1.-F);
  r+=F*min(dGGX(nh,a)*(m.rough*m.rough/a),60.)*vSm(nlc,nv,a)*nlc;
  if(m.sheen.x+m.sheen.y>0.){float ia=1./m.sheenR,sh=sqrt(max(1.-nh*nh,0.));r+=m.sheen*(2.+ia)*pow(sh,ia)/TAU/(4.*(nlc+nv-nlc*nv)+.05)*sat(nl*.8+.2);}
  if(m.coat>0.){float ca=sat(m.coatR*m.coatR+sz);r+=m.coat*(.04+.96*pow(1.-vh,5.))*min(dGGX(nh,ca)*(m.coatR*m.coatR/ca),80.)*vSm(nlc,nv,ca)*nlc;}
  return r;
}
vec3 fillE(vec3 N){return uFil.rgb*pow(sat(dot(N,uFilD.xyz)*.6+.4),1.5);} // a white card on the dark side of the lens
vec3 trans(float th,vec3 tr){return exp(-max(th-.005,0.)*tr);}
vec3 lampE(vec3 P,out vec3 L){vec3 d=uLampPos.xyz-P;float d2=dot(d,d);L=d/sqrt(d2);return uLampCol.rgb/(d2+.085);}
vec3 bounceE(vec3 P,out vec3 L){vec3 d=uBncPos.xyz-P;float d2=dot(d,d);L=d/sqrt(d2);return uBncCol.rgb*sat(-L.y)/(d2+.10);}
vec3 shade(Mat m,vec3 P,vec3 N,vec3 Ng,vec3 V){
  vec2 j=shJ();vec3 L,c=vec3(0.);
  vec3 E=lampE(P,L);float dl=length(uLampPos.xyz-P);
  c+=E*trans(lampTh(P,Ng,j),m.tr)*brdfL(m,N,V,L,.02/max(dl,.1))*mix(1.,m.ao,.5);
  L=uMoonDir.xyz;c+=MOONC*trans(moonTh(P,Ng,j.yx),m.tr)*brdfL(m,N,V,L,.004)*mix(1.,m.ao,.5);
  L=uDomeDir.xyz;c+=uDomeCol.rgb*trans(domeTh(P,Ng,j),m.tr)*m.alb*wrapD(dot(N,L),m.wrap)/PI*m.ao;
  E=bounceE(P,L);c+=E*m.alb*wrapD(dot(N,L),m.wrap)/PI*m.ao;
  c+=m.alb*mix(uAmbDn.rgb,uAmbUp.rgb,N.y*.5+.5)*.35*m.ao;
  float nv=max(dot(N,V),0.);vec3 R=reflect(-V,N);
  vec3 F=m.f0+(max(vec3(1.-m.rough),m.f0)-m.f0)*pow(1.-nv,5.);
  c+=skyRad(R,m.rough)*F*m.ao*m.env;
  if(m.coat>0.)c+=skyRad(R,m.coatR)*(.04+.96*pow(1.-nv,5.))*m.coat*m.ao;
  c+=fillE(N)*m.alb*m.ao;
  float ck=smoothstep(.60,.98,dot(R,uEyl.xyz))*sq(1.-m.rough);c+=uEyl.w*vec3(1.,.93,.84)*F*ck*1.6*m.env*m.ao; // the soft card beside the lens, mirrored in anything glossy
  return c+m.emit;
}
`;
  // hair: R + TT + TRT lobes plus a soft many-bounce body, lit through its own thickness so white fur glows
  C.hair = `
float hg(float s,float x){return exp(-.5*x*x/(s*s))/(2.5066*s);}
vec3 hairL(vec3 alb,vec3 T,vec3 Nv,vec3 V,vec3 L,float rough,float back,float area,float spec){
  float sl=dot(T,L),sv=dot(T,V),cl=sqrt(max(1.-sl*sl,1e-4)),cv=sqrt(max(1.-sv*sv,1e-4)),vl=dot(V,L);
  vec3 Lp=L-T*sl,Vp=V-T*sv;float cphi=dot(Lp,Vp)/sqrt(dot(Lp,Lp)*dot(Vp,Vp)+1e-4);
  float cd=cos(.5*abs(asin(clamp(sv,-1.,1.))-asin(clamp(sl,-1.,1.))));float ch=sqrt(sat(.5+.5*cphi));
  float b=rough*rough+area;float fr=.046+.954*pow(1.-sqrt(sat(.5+.5*vl)),5.);
  vec3 r=vec3(hg(b*1.4,sl+sv+.07)*.25*ch*fr*spec);
  r+=back*pow(alb,vec3(.5/max(cd,.3)))*hg(b*.7+.1,sl+sv-.035)*exp(-3.65*cphi-3.98)*.9;
  r+=spec*pow(alb,vec3(1.6))*hg(b*2.4,sl+sv-.14)*exp(17.*cphi-16.78)*.5*.5;
  float nl=(dot(Nv,L)+.45)/(1.45*1.45);
  r+=alb*max(nl,0.)/PI*mix(1.,cl,.45);
  return r;
}
float moonK=1.; // the fur trims turn the moon down where they face the lens: it is a rim light, it draws edges
vec3 hairShade(vec3 alb,vec3 P,vec3 T,vec3 Nv,vec3 V,float rough,float ao,float dens,float spec){
  vec2 j=shJ();vec3 L,c=vec3(0.);vec3 E=lampE(P,L);
  vec3 ab=mix(vec3(.85),vec3(1.12),1.-alb); // light that went through hair turns a little warmer
  c+=E*exp(-lampTh(P,Nv,j*2.)*dens*ab)*hairL(alb,T,Nv,V,L,rough,.55,.04,spec)*ao;
  L=uMoonDir.xyz;vec3 mo=moonK*MOONC*exp(-moonTh(P,Nv,j.yx*2.)*dens*ab)*hairL(alb,T,Nv,V,L,rough,1.15,.0,spec)*mix(ao,1.,.35);
  c+=mo/(1.+.75*max(luma(mo)-.35,0.)); // a soft shoulder: a backlit hair glows, it does not burn
  L=uDomeDir.xyz;c+=uDomeCol.rgb*exp(-domeTh(P,Nv,j)*dens*.7)*alb*max(dot(Nv,L)+.4,0.)/1.96/PI*ao;
  E=bounceE(P,L);c+=E*alb*max(dot(Nv,L)+.4,0.)/1.96/PI*ao;
  c+=alb*mix(uAmbDn.rgb,uAmbUp.rgb,Nv.y*.5+.5)*.45*ao;
  c+=alb*fillE(Nv)*mix(ao,1.,.2);
  return c;
}
`;
  C.strand = `
float pxAt(vec3 P){return uEye.w>.5?uCamR.w*max(dot(P-uEye.xyz,uCamF.xyz),.05):uCamR.w;}
vec3 toEye(vec3 P){return uEye.w>.5?normalize(uEye.xyz-P):uEye.xyz;}
vec3 ribbon(vec3 P,vec3 T,float w,float side){vec3 s=cross(T,toEye(P));float l=length(s);s=l>1e-4?s/l:uCamR.xyz;return P+s*side*.5*max(w,pxAt(P)*uCamU.w);}
`;
  // mist: thin everywhere, thicker near the ground
  C.mist = `
// the air near the lens stays clear, the wood behind dissolves
float mistTau(vec3 o,vec3 d,float s){float c0=max(uShq.w,.01);s-=c0*(1.-exp(-s/c0));float H=uFogA.y,dy=abs(d.y)<1e-3?1e-3:d.y;return uFogA.x*exp(-max(o.y,0.)/H)*H/dy*(1.-exp(-s*dy/H))+uFogA.z*s;}
vec3 mistCol(vec3 d){float m=max(dot(d,uDiscDir.xyz),0.);vec3 c=mix(uFogB.rgb,uFogC.rgb,smoothstep(-.05,.5,d.y));
  return c*(1.+uFogB.w*pow(m,3.)+uFogC.w*pow(m,18.)+uDiscDir.w*(pow(m,120.)+1.3*pow(m,700.)));}
vec3 mistOver(vec3 c,vec3 P){vec3 d=P-uEye.xyz;float s=length(d);d/=s;float T=exp(-mistTau(uEye.xyz,d,s));return c*T+mistCol(d)*(1.-T);}
`;
  C.lampLite = 'vec3 lampE(vec3 P,out vec3 L){vec3 d=uLampPos.xyz-P;float d2=dot(d,d);L=d/sqrt(d2);return uLampCol.rgb/(d2+.085);}\n';
  C.depthTest = 'uniform sampler2D tDep;uniform vec4 nf;float sceneZ(){float z=texelFetch(tDep,ivec2(gl_FragCoord.xy),0).r;return nf.x*nf.y/(nf.y-z*(nf.y-nf.x));}\n';
  C.surfFrag = `#include <frame>
#include <util>
#include <rand>
#include <noise>
#include <sky>
#include <shadow>
#include <brdf>
#include <shapes>
`;
  C.hairFrag = `#include <frame>
#include <util>
#include <rand>
#include <noise>
#include <sky>
#include <shadow>
#include <brdf>
#include <hair>
`;
  C.vert = `#include <frame>
#include <util>
#include <rand>
#include <noiseV>
#include <strand>
#include <shapes>
`;

  // ---- bake the noise volume on the GPU
  G.bakeNoise = function () {
    const gl = G.gl, n = 128, T = G.tex3(n, { mips: true });
    const P = G.prog('noise', G.FS, `uniform float z;out vec4 o;
uint H(uint x){x^=x>>16;x*=0x7feb352du;x^=x>>15;x*=0x846ca68bu;x^=x>>16;return x;}
vec3 gr(ivec3 c,uint s){c=(c+16)&15;uint h=H(uint(c.x)+16u*uint(c.y)+256u*uint(c.z)+4096u*s);float a=float(h&0xffffu)/65535.*6.2831853,u=float(h>>16)/65535.*2.-1.;return vec3(sqrt(1.-u*u)*vec2(cos(a),sin(a)),u);}
float gn(vec3 p,uint s){ivec3 i=ivec3(floor(p));vec3 f=fract(p),w=f*f*f*(f*(f*6.-15.)+10.);float r[8];
for(int k=0;k<8;k++){ivec3 c=ivec3(k&1,(k>>1)&1,k>>2);r[k]=dot(gr(i+c,s),f-vec3(c));}
return mix(mix(mix(r[0],r[1],w.x),mix(r[2],r[3],w.x),w.y),mix(mix(r[4],r[5],w.x),mix(r[6],r[7],w.x),w.y),w.z)*1.55;}
void main(){vec3 p=vec3(gl_FragCoord.xy,z+.5)/128.*16.;o=vec4(gn(p,0u),gn(p,1u),gn(p,2u),gn(p,3u));}`);
    const fb = gl.createFramebuffer(); G.finish(P); gl.bindFramebuffer(gl.FRAMEBUFFER, fb); gl.disable(gl.DEPTH_TEST); gl.disable(gl.BLEND);
    for (let z = 0; z < n; z++) { gl.framebufferTextureLayer(gl.FRAMEBUFFER, gl.COLOR_ATTACHMENT0, T.id, 0, z); gl.viewport(0, 0, n, n); G.full(P, { z }); }
    gl.bindFramebuffer(gl.FRAMEBUFFER, null); gl.deleteFramebuffer(fb); G.mips(T); G.globals.uN3 = T;
  };
})();

``````

</details>

<details>
<summary>kit/engine/kit.js</summary>

``````js
'use strict';
/* The set: one short description of the movie, light presets with automatic exposure, and sculpted parts with film materials.
   Units are metres and seconds, y is up. Everything must be a pure function of time. */
(function () {
  const G = window.G, U = window.U, F = window.F, C = G.chunks, D = U.D;
  const K = window.KIT = { updaters: [], framers: [], P: null };
  let MV = null; const num = x => { const s = String(+(+x).toFixed(6)); return /[.e]/.test(s) ? s : s + '.'; };
  K.num = num; K.v3 = a => `vec3(${a.map(num).join()})`;
  const val = (f, ...a) => typeof f === 'function' ? f(...a) : f;

  // ---------------------------------------------------------------- movie
  K.movie = d => {
    MV = K.mv = d; let a = 0; for (const s of d.shots) { s.a = a; s.b = s.to; a = s.to; } d.dur = d.dur || a;
  };
  K.update = f => K.updaters.push(f);
  K.shotOf = t => { const L = MV.shots; for (let i = 0; i < L.length - 1; i++) if (t < L[i].b - 1e-6) return i; return L.length - 1; };
  K.pose = (t, sh) => { const P = MV.pose ? MV.pose(t, sh === undefined ? K.shotOf(t) : sh) : {}; P.t = t; return P; };
  K.cam = o => {
    const E = U.norm(U.sub(o.at, o.eye)); let R = U.norm(U.cross(E, [0, 1, 0])), Up = U.cross(R, E);
    if (o.roll) { const c = Math.cos(o.roll * D), s = Math.sin(o.roll * D), r = U.add(U.mul(R, c), U.mul(Up, s)); Up = U.sub(U.mul(Up, c), U.mul(R, s)); R = r; }
    return { eye: o.eye, F: E, R, U: Up, fov: o.fov || 30, focus: Math.max(.05, U.dot(U.sub(o.focus || o.at, o.eye), E)), lens: o.lens === undefined ? .012 : o.lens, near: o.near };
  };
  K.drift = (t, a, s) => [U.n1(t * .7, s) * a, U.n1(t * .8 + 5, s + 1) * a, U.n1(t * .6 + 9, s + 2) * a]; // hand-held life, a = metres
  K.flicker = t => 1 + .045 * U.n1(t * 7.3, 11) + .035 * U.n1(t * 13.7, 12) + .03 * U.n1(t * 3.1, 13);

  // ---------------------------------------------------------------- light
  /* A preset gives a whole graded world. Override any field.
     key  = the one warm light: pos, on (point it must expose correctly), stops (+1 = twice as bright), color, size, mist
     sun  = moon or sun: dir (towards it), color, size, rim (how strongly it edges the hero compared with the set)
     sky  = up / horizon / high / down colours; disc = [angle, brightness, halo, stars], discDir if the visible disc sits elsewhere
     fog  = [ground mist, its height, haze everywhere, swirl], clear = metres of clean air in front of the lens            */
  K.presets = {
    night: { sun: { dir: [-.42, .56, -.85], color: [.80, 1.06, 1.52], size: .022, rim: 1.25 }, sky: { up: [.015, .028, .064], down: [.025, .040, .074], horizon: [.025, .053, .110], high: [.008, .017, .044] }, disc: [.030, 1, .20, 1], halo: [1.9, 3, 2.2], fog: [.028, 2.2, .019, .55], clear: 4, key: { color: [1, .565, .220], size: .016, mist: .012 }, fill: 1, eye: 1.1, look: { exposure: 1.04, bloom: .075, halation: .03, vignette: .55, saturation: 1.06, blue: .5, warm: 1, grain: .036 } },
    golden: { sun: { dir: [-.55, .26, -.79], color: [5.6, 3.35, 1.60], size: .022, rim: 1.1 }, sky: { up: [.115, .165, .30], down: [.12, .09, .06], horizon: [.80, .43, .21], high: [.20, .235, .34] }, disc: [.030, 2.0, .16, 0], halo: [.55, .8, .6], fog: [.030, 2.0, .010, .5], clear: 4, key: { color: [1, .70, .42], size: .20, mist: 0 }, fill: 1.2, eye: 1.1, look: { exposure: .80, bloom: .085, halation: .035, vignette: .5, saturation: 1.05, blue: .35, warm: 1, grain: .03 } },
    overcast: { sun: { dir: [-.4, .8, -.45], color: [.80, .86, .95], size: .16, rim: 1.2 }, sky: { up: [.36, .41, .48], down: [.11, .12, .12], horizon: [.34, .385, .43], high: [.36, .41, .48] }, disc: [.03, 0, .02, 0], halo: [.12, .1, 0], fog: [.045, 2.6, .026, .6], clear: 3, key: { color: [1, .72, .46], size: .16, mist: 0 }, fill: .8, eye: 1, look: { exposure: .86, bloom: .06, halation: .02, vignette: .5, saturation: 1.05, blue: .4, warm: 1, grain: .032 } },
    studio: { sun: { dir: [-.75, .45, -.62], color: [2.1, 2.5, 3.3], size: .10, rim: 1 }, sky: { up: [.020, .023, .032], down: [.020, .020, .024], horizon: [.030, .034, .048], high: [.010, .011, .016] }, disc: [.03, 0, .10, 0], halo: [1.2, 1.5, 0], fog: [.0, 2, .016, .3], clear: 3, key: { color: [1, .82, .64], size: .24, mist: .002 }, fill: .7, eye: 1.3, look: { exposure: 1.0, bloom: .075, halation: .028, vignette: .6, saturation: 1.05, blue: .3, warm: .8, grain: .03 } }
  };
  const mix = (a, b) => { const r = Object.assign({}, a); for (const k in b) r[k] = b[k] && typeof b[k] === 'object' && !Array.isArray(b[k]) ? mix(a[k] || {}, b[k]) : b[k]; return r; };
  K.light = (name, o) => { if (!K.presets[name]) throw new Error('no light preset ' + name); return mix(K.presets[name], o || {}); };
  function lightOf(d, cam, P, sh, center) {
    const fit = sh.fit || 1.4, k = d.key || {}, on = k.on || center, pos = k.pos || U.add(on, [.7, .8, 1.1]), dl = U.len(U.sub(pos, on)), E = 4.2 * Math.pow(2, k.stops || 0) * (k.off ? 0 : 1), kc = k.color;
    const lum = kc[0] * .2126 + kc[1] * .7152 + kc[2] * .0722, col = U.mul(kc, E * (dl * dl + .085) * .62 / lum * (k.flicker || 1));
    const side = U.dot(U.sub(pos, center), cam.R) >= 0 ? 1 : -1, back = U.mul(cam.F, -1), s = d.sun;
    const dir = (a, b) => U.norm(U.add(U.add(back, U.mul(cam.R, a)), U.mul(cam.U, b)));
    return {
      lamp: pos, lampCol: col, lampSize: k.size, lampMist: [k.mist || 0, .05, 0, 0], bounce: k.bounce === undefined ? 1 : k.bounce, bounceCol: K.groundCol || [.35, .33, .30], groundY: K.groundY0 || 0,
      moonDir: U.norm(s.dir), discDir: U.norm(d.discDir || s.dir), moonCol: s.color, moonSize: s.size, moonDisc: d.disc, halo: d.halo[2], rim: s.rim === undefined ? 1 : s.rim,
      moonFit: fit, domeFit: fit * .95, farC: sh.farCenter || (m => [m[0], 0, m[2] - 3])(K.mid(MV.shots.indexOf(sh)).center), farT: (sh.a + sh.b) / 2, farE: sh.farFit || 24, farBlur: .07, clear: d.clear,
      ambUp: d.sky.up, ambDn: d.sky.down, fogA: d.fog, fogB: [...d.sky.horizon, d.halo[0]], fogC: [...d.sky.high, d.halo[1]],
      eyeLight: [...(d.eyeDir ? U.norm(d.eyeDir) : dir(.42 * side, .42)), d.eye], fill: U.mul([.205 * (.6 + .4 * kc[0]), .150 * (.55 + .45 * kc[1] / .565), .110 * (.6 + .4 * kc[2] / .3)], d.fill), fillDir: dir(-.5 * side, .05)
    };
  }
  K.direct = {
    shotOf: t => K.shotOf(t), passes: s => MV.shots[s].passes,
    frame(t, sh) { for (const f of K.framers) f(t, sh); },
    sub(ts, sh) {
      const P = K.pose(ts, sh), s = MV.shots[sh]; K.P = P; const c = val(s.center, P, ts) || P.center || [0, .8, 0]; let cam = K.cam(s.cam(ts, P)), d = s.light(ts, P);
      const O = K.orbit; let near;
      if (O) { const a = O.yaw * D, b = O.pitch * D, at = O.at || c, dd = O.dist || 3; cam = K.cam({ at, eye: U.add(at, [Math.sin(a) * Math.cos(b) * dd, Math.sin(b) * dd, Math.cos(a) * Math.cos(b) * dd]), fov: O.fov || 26, lens: 0, near: .05 }); if (O.studio) d = K.light('studio', { key: { pos: U.add(cam.eye, U.add(U.mul(cam.R, dd * .5), U.mul(cam.U, dd * .5))), on: at }, sun: { color: [1.2, 1.4, 1.8] }, sky: { up: [.10, .11, .13], down: [.07, .07, .07], horizon: [.10, .11, .13], high: [.08, .09, .10] }, fog: [0, 1, 0, 0] }); }
      const S = { cam, light: lightOf(d, cam, P, s, c), center: c, P, ts, sh, shot: s, keep: val(s.keep, P, ts), farKey: (O ? 'o' : 's') + sh + d.sun.dir.map(v => v.toFixed(3)) };
      for (const f of K.updaters) f(P, S); return S;
    },
    look(t, sh) {
      const s = MV.shots[sh], P = K.pose(t, sh), L = Object.assign({}, s.light(t, P).look, val(s.look, t) || {}); let fade = 1; if (MV.fadeOut) fade *= 1 - U.ss(MV.dur - MV.fadeOut, MV.dur, t);
      return { look: [L.exposure, L.bloom, L.halation, L.vignette], look2: [L.saturation, L.blue, L.warm, L.grain], fade };
    }
  };
  // camera in the middle of a shot: used once per shot to decide how much detail far things need
  const mids = {}; K.mid = sh => { if (!mids[sh]) { const s = MV.shots[sh], t = (s.a + s.b) / 2, P = K.pose(t, sh); mids[sh] = K.cam(s.cam(t, P)); mids[sh].P = P; mids[sh].center = val(s.center, P, t) || P.center || [0, .8, 0]; } return mids[sh]; };
  const px1 = (cam, p) => Math.max(U.len(U.sub(p, cam.eye)), .1) * Math.tan(cam.fov * D / 2) * 2 / F.H;
  // strands: how many to draw and how much wider, so that none is thinner than the film can hold
  K.lod = (sh, p, w) => { const O = K.orbit, m = O ? { eye: U.add(p, [0, 0, O.dist || 3]), fov: O.fov || 26 } : K.mid(sh), q = O ? p : (K.midAt ? K.midAt : p), r = px1(m, q) * .75 / w; if (r <= 1) return [1, 1]; const f = Math.max(1 / r, .16); return [f, Math.min(Math.pow(1 / f, .85), 6)]; };

  // ---------------------------------------------------------------- materials
  /* s: P world point, V to the lens, o rest-space point, n rest-space normal, R rest->world, x masks from map().yzw, ao, px (metres per pixel), uv, T, B */
  C.mats = `
struct Pt{vec3 P,V,o,n;mat3 R;vec4 x;float ao,px;vec2 uv;vec3 T,B;};
#ifndef DET
#define DET 1.
#endif
float dt(Pt s,float f){return smoothstep(1.6,.4,s.px*f*DET);} // fades a pattern out before it is too fine for the film
vec3 bump(vec3 N,Pt s,vec3 g){g=s.R*g;return normalize(N+g-N*dot(g,N));}
void skin(inout Mat m,inout vec3 N,Pt s,vec3 col,float blush){
  vec3 q=s.o*DET;vec4 a=n3(q*620.),b=n3(q*210.),c=n3(q*82.+3.);N=bump(N,s,a.xyz*.10*dt(s,620.)+b.yzx*.085*dt(s,210.)+c.xyz*.04);
  float mo=n3(q*46.).x*.55+n3(q*110.).y*.45+n3(q*17.).z*.5+b.w*.3;m.alb=mix(col,col*vec3(1.05,.50,.49),sat(blush*(.82+.24*mo)))*(1.+.065*mo);m.alb*=mix(vec3(.62,.42,.36),vec3(1.),smoothstep(.15,.85,s.ao));
  m.rough=.44-.08*blush;m.f0=vec3(.030);m.wrap=vec3(.36,.17,.11);m.tr=vec3(70.,190.,300.)*DET;m.sheen=vec3(.045,.038,.034);m.sheenR=.4;m.env=.55;}
void felt(inout Mat m,inout vec3 N,Pt s,vec3 col){ // heavy wool, plush, velvet
  vec3 q=s.o*DET;vec4 a=n3(q*430.),b=n3(q*165.+7.),c=n3(q*46.+3.);float f1=dt(s,430.),f2=dt(s,165.);N=bump(N,s,a.xyz*.17*f1+b.xyz*.19*f2+c.xyz*.06);
  float fl=n3(q*vec3(900.,260.,900.)).x*f1;m.alb=col*(1.+.16*c.z+.13*b.z*f2+.22*fl)*mix(.5,1.,s.ao);m.rough=.86;m.f0=vec3(.03);m.wrap=vec3(.10);m.sheen=(col*.55+vec3(.035,.030,.032))*1.15;m.sheenR=.42;m.env=.35;}
void wool(inout Mat m,inout vec3 N,Pt s,vec3 col){ // the same with a woven twill: needs s.uv in metres, s.T and s.B (tube, surface)
  felt(m,N,s,col);float f=dt(s,420.),w=(s.uv.x+s.uv.y*1.15)*2350.*DET+n3(vec3(s.uv*165.*DET,7.)).x*1.3;N=normalize(N-(s.T+s.B)*cos(w)*.085*f);m.alb*=1.+.10*sin(w)*f;}
float knitH(vec2 uv,out float al){float x=abs(fract(uv.x)-.5)*2.,y=uv.y-x*.78,t=fract(y)*2.-1.;al=x+t*.35;return sqrt(max(1.-t*t*.96,0.))*(.30+.70*pow(sin(PI*clamp(x*.92+.05,0.,1.)),.55));}
void knit(inout Mat m,inout vec3 N,Pt s,vec3 col,vec2 uv,vec3 pu,vec3 pv,float stitch){ // uv in stitches, pu/pv world directions of uv, stitch = size in metres
  float al,a1,h=knitH(uv,al),e=.06,k=smoothstep(stitch*.85,stitch*.26,s.px);float hx=(knitH(uv+vec2(e,0.),a1)-knitH(uv-vec2(e,0.),a1))/(2.*e),hy=(knitH(uv+vec2(0.,e),a1)-knitH(uv-vec2(0.,e),a1))/(2.*e);
  N=normalize(N-(pu*hx+pv*hy)*.62*k);float fib=n3(vec3(uv*3.,al*7.)*2.2).x;float hh=mix(.8,h,k);m.alb=col*(.86+.25*fib)*mix(.36,1.05,hh)*(1.+.10*n3(s.o*60.*DET).z);
  m.rough=.85;m.f0=vec3(.03);m.sheen=(m.alb*.8+vec3(.03))*1.1;m.sheenR=.45;m.wrap=vec3(.14);m.ao*=mix(.55,1.,hh);m.env=.3;}
void knitY(inout Mat m,inout vec3 N,Pt s,vec3 col,vec2 c,float r,float stitch){ // knitting that runs round the vertical axis through (c.x, c.y=z)
  vec2 d=s.o.xz-c;float n=max(6.,floor(TAU*r/(stitch*1.15)));vec3 pv=vec3(0,-1,0),pu=normalize(cross(pv,s.n)+vec3(1e-4,0,0));knit(m,N,s,col,vec2(atan(d.y,d.x)/TAU*n,-s.o.y/stitch),normalize(s.R*pu),normalize(s.R*pv),stitch);}
void leather(inout Mat m,inout vec3 N,Pt s,vec3 col,float wear,float polish){
  vec3 q=s.o*DET;vec4 a=n3(q*620.),b=n3(q*230.),c=n3(q*60.);N=bump(N,s,a.xyz*.11*dt(s,620.)+b.yzx*.12*dt(s,230.)+c.xyz*.045);
  float w=sat(wear*(.7+.9*c.w));m.alb=mix(col*(1.+.22*c.x+.10*b.x),col*2.6+vec3(.035,.022,.012),w*.75);m.rough=mix(.46,.60,w)+.07*c.y;m.f0=vec3(.045);m.coat=polish*(1.-.5*w);m.coatR=.26+.07*c.z;m.wrap=vec3(.03);}
void metal(inout Mat m,inout vec3 N,Pt s,vec3 f0,float rough,float grime){ // brass .86,.60,.255  gold 1,.71,.29  steel .56,.57,.58  copper .95,.64,.54
  vec3 q=s.o*DET;vec4 a=n3(q*380.),b=n3(q*90.),c=n3(q*24.);N=bump(N,s,b.xyz*.035+a.xyz*.03*dt(s,380.));float t=sat(grime+.35*c.x+.25*b.w);
  m.alb=vec3(.02);m.f0=mix(f0,f0*vec3(.35,.29,.29),t*.8);m.rough=mix(rough,rough+.23,t)+.05*b.x;m.env=1.;}
void plastic(inout Mat m,inout vec3 N,Pt s,vec3 col,float rough,float coat){vec4 b=n3(s.o*40.*DET);N=bump(N,s,b.xyz*.012);m.alb=col*(1.+.04*b.w);m.rough=rough+.03*b.x;m.f0=vec3(.04);m.coat=coat;m.coatR=.10;m.wrap=vec3(.06);}
void clay(inout Mat m,inout vec3 N,Pt s,vec3 col){vec3 q=s.o*DET;vec4 a=n3(q*22.),b=n3(q*80.),c=n3(q*300.);N=bump(N,s,a.xyz*.10+b.xyz*.10+c.xyz*.06*dt(s,300.));m.alb=col*(1.+.10*a.w+.08*b.w)*mix(.6,1.,s.ao);m.rough=.62;m.wrap=vec3(.16,.12,.10);m.f0=vec3(.035);}
void wax(inout Mat m,inout vec3 N,Pt s,vec3 col,float thru){vec4 b=n3(s.o*36.*DET);N=bump(N,s,b.xyz*.03);m.alb=col*(1.+.06*b.w);m.rough=.38;m.coat=.25;m.coatR=.22;m.wrap=vec3(.35)*col+.08;m.tr=mix(vec3(260.),(1.2-col)*60.,thru)*DET;} // petals, leaves, fruit, candles, gummy things: light passes through thin parts
void wood(inout Mat m,inout vec3 N,Pt s,vec3 col,vec3 axis){vec3 q=s.o*DET;float h=dot(q,axis);vec3 r=q-axis*h;vec4 w=n3(q*9.);float g=length(r+w.xyz*.018)*150.;float ring=pow(.5+.5*sin(g+w.w*3.),2.);vec4 f=n3(r*340.+axis*h*22.);
  m.alb=col*mix(1.12,.62,ring)*(1.+.22*f.x);N=bump(N,s,f.xyz*.12*dt(s,340.)+w.xyz*.05);m.rough=.58+.1*ring;m.f0=vec3(.035);m.wrap=vec3(.05);}
void bark(inout Mat m,inout vec3 N,Pt s,vec3 col){vec3 q=s.o*DET*vec3(1.,.28,1.);vec4 a=n3(q*42.),b=n3(q*120.),c=n3(s.o*DET*14.);float cr=smoothstep(-.3,.35,a.x+.4*b.x);N=bump(N,s,a.xyz*.5+b.xyz*.3);m.alb=col*mix(.35,1.1,cr)*(1.+.2*c.x)*mix(.5,1.,s.ao);m.rough=.88;m.wrap=vec3(.05);}
void stone(inout Mat m,inout vec3 N,Pt s,vec3 col){vec3 q=s.o*DET;vec4 a=n3(q*11.),b=n3(q*38.),c=n3(q*150.),e=n3(q*420.);N=bump(N,s,a.xyz*.10+b.xyz*.16+c.xyz*.14*dt(s,150.)+e.xyz*.12*dt(s,420.));m.alb=col*(1.+.22*a.w+.18*b.w+.12*c.w)*mix(.45,1.,s.ao);m.rough=.82;m.f0=vec3(.035);m.wrap=vec3(.03);}
void snowy(inout Mat m,inout vec3 N,Pt s){vec4 b=n3(s.o*14.*DET),c=n3(s.o*45.*DET),e=n3(s.o*170.*DET),f=n3(s.o*430.*DET);N=bump(N,s,b.xyz*.10+c.xyz*.12+e.xyz*.16*dt(s,170.)+f.xyz*.22*dt(s,430.));m.alb=vec3(.88,.91,.95)*(1.+.05*e.w)*mix(vec3(.72,.80,.92),vec3(1.),s.ao);m.rough=.55;m.f0=vec3(.03);m.wrap=vec3(.20,.24,.30);m.tr=vec3(60.,44.,34.);m.sheen=vec3(0.);m.coat=0.;m.ao=mix(.55,1.,s.ao);
  vec3 g=floor(s.o*DET*520.);float r=h21(g.xy+g.z*17.);vec3 gn=normalize(N+(h33(g)-.5)*1.7);vec3 Hl=normalize(normalize(uLampPos.xyz-s.P)+s.V),Hm=normalize(uMoonDir.xyz+s.V);vec3 L;vec3 E=lampE(s.P,L);
  m.emit+=(E*pow(sat(dot(gn,Hl)),500.)*sat(dot(N,L)*4.)*trans(lampTh(s.P,N,vec2(0.)),vec3(900.))+uMoonCol.rgb*pow(sat(dot(gn,Hm)),300.)*sat(dot(N,uMoonDir.xyz)*4.)*trans(moonTh(s.P,N,vec2(0.)),vec3(900.)))*step(.72,r)*1.4*dt(s,300.);}
void dust(inout Mat m,inout vec3 N,Pt s,vec3 col,float amount){ // snow, dust, pollen or frost that has settled on whatever faces up
  float up=(s.R*s.n).y,k=n3(s.o*62.*DET).x*.42+n3(s.o*230.*DET).y*.46+n3(s.o*24.*DET).z*.5;float a=smoothstep(.10,.42,k*.8+up*.62-.95+amount);m.alb=mix(m.alb,col,a);m.rough=mix(m.rough,.75,a);m.coat*=1.-a;m.f0=mix(m.f0,vec3(.03),a);m.wrap=mix(m.wrap,vec3(.2),a);m.sheen*=1.-a;if(a>.01)N=bump(N,s,n3(s.o*420.*DET).xyz*.22*a);}
void seam(float d,float along,inout Mat m,inout vec3 N,vec3 A,vec3 thread,float px){ // a sewn line: d = metres across it, along = metres along it, A = world direction of growing d
  float k=smoothstep(3.2,.8,px*400.);m.alb*=1.-.55*g1(d,.003);N=normalize(N+A*(d/.004)*exp(-d*d/2.5e-5)*.75);m.alb=mix(m.alb,thread,g1(abs(d)-.0062,.0011)*step(.30,fract(along/.0085))*k*.75);}
`;
  // declare uniforms from plain JS values
  const decl = K.decl = u => Object.keys(u || {}).map(k => { const v = u[k]; return `uniform ${typeof v === 'number' ? 'float' : v.length === 2 ? 'vec2' : v.length === 3 ? 'vec3' : 'vec4'} ${k};`; }).join('\n') + '\n';
  K.matFrag = o => `#include <surfFrag>
${o.detail ? '#define DET ' + num(o.detail) : ''}
#include <mats>
${decl(o.uniforms)}${o.glsl || ''}
in vec3 vP,vN,vO,vNo,vT;in mat3 vR;in vec4 vX;in vec2 vUV;in float vA;out vec4 o;
void material(inout Mat m,inout vec3 N,Pt s){vec3 o=s.o;vec4 x=s.x;
${o.mat || 'clay(m,N,s,vec3(.5));'}
}
void main(){vec3 N=normalize(vN),V=normalize(uEye.xyz-vP);if(dot(N,V)<0.)N=-N;vec3 Ng=N,T=normalize(vT-N*dot(vT,N)+1e-5);
Pt s=Pt(vP,V,vO,normalize(vNo),vR,vX,vA,uCamR.w*max(dot(vP-uEye.xyz,uCamF.xyz),.01),vUV,T,cross(N,T));Mat m=matDef();m.ao=mix(.3,1.,vA);material(m,N,s);o=vec4(shade(m,vP,N,Ng,V),1.);}`;
  K.m4 = (f, s) => { if (!Array.isArray(s)) return U.m4(f, s); const m = U.m4(f); for (let c = 0; c < 3; c++) for (let r = 0; r < 3; r++) m[c * 4 + r] *= s[c]; return m; };

  // ---------------------------------------------------------------- sculpted parts
  /* K.part(name, { map: 'vec4 map(vec3 p){...}' (distance, then three free masks), box: [min,max], h: voxel size, mat: material GLSL,
       glsl: helpers for map, deform and mat, deform: 'vec3 deform(vec3 p){...}', uniforms, bones: [rest frames], weights: 'w[0]=...;w[1]=...;', ao, detail, world })
     then every sub-frame: part.at(frame, scale) and / or part.pose([bone frames]) */
  K.placeGLSL = o => `uniform mat4 M;\n${decl(o.uniforms)}${o.glsl || ''}\n${o.deform || 'vec3 deform(vec3 p){return p;}'}\n` + (o.bones ? `#define NB ${o.bones.length}\nuniform mat4 J[NB];void weights(vec3 p,inout float w[NB]){${o.weights}}\n` : '') + `
mat4 poseM(vec3 p){${o.bones ? 'float w[NB];for(int i=0;i<NB;i++)w[i]=0.;weights(p,w);float s=1e-5;for(int i=0;i<NB;i++)s+=max(w[i],0.);mat4 A=mat4(0.);for(int i=0;i<NB;i++)A+=J[i]*(max(w[i],0.)/s);return M*A;' : 'return M;'}}
`;
  const I16 = U.m4(U.I());
  K.part = (name, o) => {
    const S = G.sculptor(name, (o.glsl || '') + o.map), box = o.box, size = Math.max(...[0, 1, 2].map(i => box[1][i] - box[0][i])), h = o.h || size / 150;
    const t0 = performance.now(), Me = S.mesh({ min: box[0], max: box[1], h, it: 3, ao: o.ao === undefined ? size * .14 : o.ao, eps: o.eps || h * .7 });
    if (!Me.index.length) throw new Error(`part "${name}": the box contains no surface. Check box and map`);
    const mn = [1e9, 1e9, 1e9], mx = [-1e9, -1e9, -1e9]; for (let i = 0; i < Me.pos.length; i += 3) for (let c = 0; c < 3; c++) { mn[c] = Math.min(mn[c], Me.pos[i + c]); mx[c] = Math.max(mx[c], Me.pos[i + c]); }
    if (!o.open) for (let c = 0; c < 3; c++) if (mn[c] - box[0][c] < h * 1.6 || box[1][c] - mx[c] < h * 1.6) K.warn(`part "${name}" touches its box on axis ${'xyz'[c]}: it will have a hole there. Make the box larger`);
    const cen = U.lerp3(mn, mx, .5), rad = U.len(U.sub(mx, mn)) / 2, U_ = Object.assign({ M: I16, grow: 0 }, o.uniforms || {}), grow = new Float32Array(Me.n * 2);
    if (o.bones) { U_.J = new Float32Array(16 * o.bones.length); o.bones.forEach((_, i) => U_.J.set(I16, i * 16)); }
    const vs = `#include <vert>
${K.placeGLSL(o)}
in vec3 aPos;in vec4 aNor;in vec4 aExt;in vec2 aUV;uniform float grow;out vec3 vP,vN,vO,vNo,vT;out mat3 vR;out vec4 vX;out vec2 vUV;out float vA;
void main(){vec3 n=aNor.xyz;mat4 A=poseM(aPos);
#ifdef SHADOW
gl_Position=uVP*(A*vec4(deform(aPos+n*aUV.x*grow),1.));return;
#endif
vec3 p=deform(aPos);${o.deform ? `vec3 t=normalize(cross(n,abs(n.y)<.9?vec3(0,1,0):vec3(1,0,0))),b=cross(n,t);float e=${num(h * .5)};vec3 q=cross(deform(aPos+t*e)-p,deform(aPos+b*e)-p);if(dot(q,q)>1e-24){q=normalize(q);n=dot(q,n)<0.?-q:q;}` : ''}
mat3 A3=mat3(A);vP=(A*vec4(p,1.)).xyz;vN=transpose(inverse(A3))*n;vO=aPos;vNo=aNor.xyz;vX=vec4(aExt.xyz,aExt.w);vA=aNor.w;vR=A3/max(length(A3[0]),1e-5);vT=A3*cross(vec3(0,1,0),n)+vec3(1e-5);vUV=vec2(0.);gl_Position=uVP*vec4(vP,1.);}`;
    const it = F.item({ name, geo: G.geo({ attrs: { aPos: [Me.pos, 3], aNor: [Me.nor, 4], aExt: [Me.ext, 4], aUV: [grow, 2] }, index: Me.index }), U: U_, vs, fs: K.matFrag(o), defs: o.world ? ['WORLD'] : [], cast: o.cast === undefined ? (o.world ? 'mldf' : 'mld') : o.cast, vis: o.vis });
    it.mesh = Me; it.o = o; it.frame = U.I(); it.scale = 1; it.sculpt = S; it.cen = cen; it.rad = rad;
    const rinv = (o.bones || []).map(b => U.inv(Array.isArray(b) ? U.at(b, U.I()) : b)); let pc = null, pr = 1.0;
    it.at = (f, s) => { it.frame = f; it.scale = s === undefined ? 1 : s; U_.M = K.m4(f, it.scale); return it; };
    it.pose = fr => { fr.forEach((f, i) => U_.J.set(U.m4(U.compose(f, rinv[i])), i * 16)); const L = fr.map((f, i) => U.pt(U.compose(f, rinv[i]), cen)); pc = U.mul(L.reduce(U.add), 1 / L.length); pr = 1 + Math.max(...L.map(q => U.len(U.sub(q, pc)))) / rad; return it; };
    it.bs = o.bs ? () => o.bs(K.P) : () => { const s = Array.isArray(it.scale) ? Math.max(...it.scale) : it.scale; return [...U.pt(it.frame, U.mul(pc || cen, s)), rad * s * pr * 1.15 + .02]; };
    if (window.DEV) console.log(`part ${name}: ${Me.index.length / 3 | 0} triangles, voxel ${(h * 1000).toFixed(2)} mm, ${Math.round(performance.now() - t0)} ms`);
    return it;
  };
  K.warns = []; K.warn = m => { if (!K.warns.includes(m)) { K.warns.push(m); console.warn('KIT: ' + m); } };

  // ---------------------------------------------------------------- instanced scenery made from one sculpt
  K.scatter = (name, o, list) => { // list: [{p:[x,y,z], s, yaw, pitch, roll}]
    const S = G.sculptor(name, (o.glsl || '') + o.map), box = o.box, size = Math.max(...[0, 1, 2].map(i => box[1][i] - box[0][i])), h = o.h || size / 60, Me = S.mesh({ min: box[0], max: box[1], h, it: 3, ao: o.ao === undefined ? size * .14 : o.ao, eps: h * .7 });
    const n = list.length, A = [0, 1, 2, 3].map(() => new Float32Array(n * 4)); list.forEach((q, i) => { const m = U.m4(U.at(q.p, U.euler(q.yaw || 0, q.pitch || 0, q.roll || 0)), q.s || 1); for (let c = 0; c < 4; c++) for (let k = 0; k < 4; k++) A[c][i * 4 + k] = k === 3 ? (c === 0 ? U.fract(Math.sin(i * 91.7 + 3) * 4371.3) : 0) : m[c * 4 + k]; });
    return F.item({
      name, defs: ['WORLD'], cast: o.cast === undefined ? 'fml' : o.cast, vis: o.vis, U: Object.assign({}, o.uniforms || {}), bs: o.bs || (() => [0, 0, 0, 60]), geo: G.geo({ attrs: { aPos: [Me.pos, 3], aNor: [Me.nor, 4], aExt: [Me.ext, 4], aI0: [A[0], 4, 1], aI1: [A[1], 4, 1], aI2: [A[2], 4, 1], aI3: [A[3], 4, 1] }, index: Me.index, inst: n }),
      vs: `#include <vert>
${decl(o.uniforms)}
in vec3 aPos;in vec4 aNor,aExt,aI0,aI1,aI2,aI3;out vec3 vP,vN,vO,vNo,vT;out mat3 vR;out vec4 vX;out vec2 vUV;out float vA;
${o.sway || 'vec3 sway(vec3 p,vec3 w,float r){return w;}'}
void main(){mat3 A=mat3(aI0.xyz,aI1.xyz,aI2.xyz);vP=sway(aPos,A*aPos+aI3.xyz,aI0.w);vN=A*aNor.xyz;vO=aPos+aI0.w*7.;vNo=aNor.xyz;vX=vec4(aExt.xyz,aI0.w);vA=aNor.w;vR=A/length(A[0]);vT=A*cross(vec3(0,1,0),aNor.xyz)+1e-5;vUV=vec2(0.);gl_Position=uVP*vec4(vP,1.);}`, fs: K.matFrag(o)
    });
  };
})();

``````

</details>

<details>
<summary>kit/engine/main.js</summary>

``````js
'use strict';
/* Starts the film: builds once, then window.renderAt(seconds) draws any frame, always the same for the same number. */
(function () {
  const G = window.G, F = window.F, U = window.U, K = window.KIT, cv = document.getElementById('film'), note = document.getElementById('note'); let fail = null, ready = false, taken = false, raf = 0; const t0 = performance.now(); window.LOG = [];
  try {
    if (!K.mv) throw new Error('movie.js never called KIT.movie({...})');
    G.init(cv); G.bakeNoise(); F.init(); K.mv.build(); G.finishAll(); ready = true; const e = G.gl.getError(); if (e) console.warn('GL error after build: ' + e);
  } catch (e) { fail = e; console.error('BUILD ' + (e.stack || e.message || e)); }
  if (note) note.remove();
  const dbg = G.gl && G.gl.getExtension('WEBGL_debug_renderer_info'); window.FILM = { dur: K.mv ? K.mv.dur : 0, shots: K.mv ? K.mv.shots.map(s => [s.a, s.b]) : [], gpu: dbg ? G.gl.getParameter(dbg.UNMASKED_RENDERER_WEBGL) : '', build: Math.round(performance.now() - t0), warns: K.warns, error: fail && String(fail.message || fail) };
  window.renderAt = async function (t, o) { if (fail) throw fail; taken = true; if (raf) { cancelAnimationFrame(raf); raf = 0; } o = o || {}; K.orbit = o.orbit || null; F.render(U.clamp(t, 0, K.mv.dur - 1e-4), { direct: K.direct, N: o.passes }); F.sync(); };
  if (ready) setTimeout(() => { if (taken) return; const s0 = performance.now(); let n = 3; const tick = () => { if (taken) return; const a = performance.now(); F.render(((a - s0) / 1000) % K.mv.dur, { direct: K.direct, N: n }); F.sync(); const d = performance.now() - a; n = U.clamp(d > 60 ? n - 1 : d < 34 ? n + 1 : n, 2, 8); raf = requestAnimationFrame(tick); }; tick(); }, 1500); // opened in a browser: a rough live preview
})();

``````

</details>

<details>
<summary>kit/engine/parts.js</summary>

``````js
'use strict';
/* Ready-made builders: eyes with real lids, cloth surfaces, bent sleeves, turned and bent metal, glass, flames, lettering. */
(function () {
  const G = window.G, U = window.U, F = window.F, K = window.KIT, C = G.chunks, D = U.D, TAU = Math.PI * 2, num = K.num, v3 = K.v3, f3 = a => new Float32Array(a);

  // ---------------------------------------------------------------- eyes
  /* E = K.eyes({ c: [x,y,z] of the LEFT eyeball centre in head space (the right one is mirrored), r, yaw: turned out (radians), iris: [r,g,b], irisSize: .47, pupil: .56, slit: 0..1,
                  open: [upper, lower] lid angles (radians), tilt })
     In the head: glsl: E.glsl, map: '... d = lids(d, p, lid); ...' (carves the socket and adds the lids; lid = mask), deform: 'vec3 deform(vec3 p){return blink(p);}', uniforms: { eyeK: [0,0,0,0] }
     Every sub-frame: E.set(headFrame, { blink, squint (0 neutral .. 1 smiling eyes), look: [yaw, pitch] degrees }); it also drives the lids of head.U.eyeK when head is given: K.eyes({ ..., head: () => part }) */
  K.eyes = function (o) {
    o = Object.assign({ c: [.06, .02, .0975], r: .0385, yaw: .19, iris: [.150, .070, .028], irisSize: .475, pupil: .56, slit: 0, open: [.425, .262], tilt: .09, sclera: [.80, .745, .69], lids: true, scale: 1 }, o);
    const cs = num(Math.cos(o.yaw)), sn = num(Math.sin(o.yaw)), r = o.r;
    const glsl = `
#define EYE_C ${v3(o.c)}
#define EYE_R ${num(r)}
#define EYE_K ${num(r / .0385)}
#define LID_AZ .90
float lidU(float a){float k=max(1.-a*a,0.);return ${num(o.open[0])}*pow(k,.56)-${num(o.tilt)}*a-.012;}
float lidL(float a){float k=max(1.-a*a,0.);return -${num(o.open[1])}*pow(k,.72)-${num(o.tilt)}*a-.012;}
vec3 toEye3(vec3 p,float s){vec3 q=vec3(p.x*s,p.y,p.z)-EYE_C;return vec3(${cs}*q.x-${sn}*q.z,q.y,${sn}*q.x+${cs}*q.z);}
vec3 fromEye3(vec3 q,float s){vec3 r=vec3(${cs}*q.x+${sn}*q.z,q.y,-${sn}*q.x+${cs}*q.z)+EYE_C;return vec3(r.x*s,r.y,r.z);}
float lids(float d,vec3 p,out float lid){float s=p.x<0.?-1.:1.;vec3 e=toEye3(p,s);float r=length(e),k=EYE_K,front=smoothstep(.02,.62,e.z/EYE_R);
  d=smax(d,-(r-EYE_R*1.143+.016*k*(1.-front)),.013*k);float az=atan(e.x,e.z),el=asin(clamp(e.y/max(r,1e-4),-1.,1.)),a=az/LID_AZ;float shell=abs(r-(EYE_R+.0030*k))-.0021*k;
  float open=min(lidU(a)-el,el-lidL(a))*EYE_R;if(abs(a)>1.)open=-length(vec2((abs(a)-1.)*LID_AZ,el-lidU(sign(a))))*EYE_R;shell=smax(shell,open,.0022*k)+mix(.016*k,0.,front);
  shell-=.0021*k*exp(-pow((el-lidL(clamp(a,-1.,1.))+.30)/.17,2.))*smoothstep(1.25,.4,abs(a));lid=smoothstep(.0055*k,.0005*k,abs(r-(EYE_R+.0030*k)-.001*k))*front;return smin(d,shell,.0105*k);}
vec3 blinkK(vec3 p,vec4 fc){float s=p.x<0.?-1.:1.;vec3 e=toEye3(p,s);float r=length(e),R=EYE_R;if(r<R*1.35){float b=s>0.?fc.x:fc.y,az=atan(e.x,e.z),el=asin(clamp(e.y/r,-1.,1.)),a=clamp(az/LID_AZ,-1.,1.),up=lidU(a),lo=lidL(a),rw=smoothstep(R*1.30,R*1.08,r)*smoothstep(1.35,1.,abs(az/LID_AZ));
  float kc=sqrt(max(1.-a*a,0.)),sq_=fc.z*.10*kc,close=lo+.10*kc+sq_,w=1.-smoothstep(up+.02,1.18,el);if(el<(up+lo)*.5)w=0.;float w2=1.-smoothstep(-lo-.02,.95,-el);if(el>(up+lo)*.5)w2=0.;
  el+=rw*(w*(b*(close-up)-(1.-b)*sq_*.55)+w2*(sq_*(1.-b*.3)+b*.08*kc));e=r*vec3(sin(az)*cos(el),sin(el),cos(az)*cos(el));p=fromEye3(e,s);}return p;}
`;
    const E = { glsl, o }, UE = { M: U.m4(U.I()), eyeK: [0, 0, 0, 0] }, g = U.grid(72, 48), geo = G.geo({ attrs: { aUV: [g.uv, 2] }, index: g.ix });
    E.head = `vec3 blink(vec3 p){return blinkK(p,eyeK);}\n`;
    E.items = [1, -1].map(s => F.item({
      name: 'eye', cast: '', vis: o.vis, geo, U: { s, gaze: [0, 0, 1], M: UE.M, eyeK: UE.eyeK }, bs: () => [0, 0, 0, 1],
      vs: `#include <vert>
${glsl}
in vec2 aUV;uniform mat4 M;uniform float s;out vec3 vP,vQ;
void main(){float th=aUV.y*PI,ph=aUV.x*TAU;vec3 n=vec3(sin(th)*cos(ph),sin(th)*sin(ph),cos(th));vQ=n;vP=(M*vec4(fromEye3(n*EYE_R,s),1.)).xyz;gl_Position=uVP*vec4(vP,1.);}`,
      fs: `#include <surfFrag>
${glsl}
in vec3 vP,vQ;uniform mat4 M;uniform float s;uniform vec3 gaze;uniform vec4 eyeK;out vec4 o;
void main(){mat3 M3=mat3(M)/length(M[0].xyz);vec3 q=normalize(vQ);vec3 n0=fromEye3(q,s)-fromEye3(vec3(0.),s);vec3 N=normalize(M3*n0),V=normalize(uEye.xyz-vP);
  vec3 Vl=transpose(M3)*V;Vl.x*=s;Vl=vec3(${cs}*Vl.x-${sn}*Vl.z,Vl.y,${sn}*Vl.x+${cs}*Vl.z);
  vec3 gz=normalize(gaze);vec3 ux=normalize(cross(vec3(0,1,0),gz)),uy=cross(gz,ux);float ca=dot(q,gz);const float IR=${num(o.irisSize)};float ang=acos(clamp(ca,-1.,1.));
  vec3 cn=normalize(q+(q-gz*ca)*.55*smoothstep(IR*1.12,IR*.6,ang));vec3 rf=refract(-Vl,cn,1./1.34);float depth=(ca-cos(IR)*.985+.040);float tt=depth/max(-dot(rf,gz),.25);vec3 hp=q+rf*max(tt,0.);
  vec2 iu=vec2(dot(hp,ux),dot(hp,uy))/sin(IR);float ir=length(iu),ia=atan(iu.y,iu.x);
  float fib=n3(vec3(cos(ia)*5.2,sin(ia)*5.2,ir*1.1+4.)*2.1).x*.6+n3(vec3(cos(ia)*12.,sin(ia)*12.,ir*1.6)*2.).y*.4;vec3 I0=${v3(o.iris)};
  vec3 ic=mix(I0,I0*.42,smoothstep(.45,.95,ir+fib*.16));ic=mix(ic,I0*1.62,g1(ir-.66,.10)*.60*(.7+fib));ic*=.80+.50*fib;ic*=mix(1.,.20,smoothstep(.80,1.0,ir));
  float pr=length(iu*vec2(1.+${num(o.slit * 3.2)},1.-${num(o.slit * .35)}));float pup=${num(o.pupil)};ic*=smoothstep(pup-.05,pup+.05,pr);
  float im=smoothstep(1.03,.94,ir)*smoothstep(IR*1.15,IR*1.02,ang);float az=atan(q.x,q.z),el=asin(clamp(q.y,-1.,1.)),a=clamp(az/LID_AZ,-1.,1.);
  vec3 S0=${v3(o.sclera)};vec3 sc=mix(S0,S0*vec3(.90,.54,.48),smoothstep(.55,1.05,abs(az/LID_AZ))*.55);
  float b=s>0.?eyeK.x:eyeK.y,kc=sqrt(max(1.-a*a,0.));float up=mix(lidU(a),lidL(a)+.10*kc,b)-.055*eyeK.z*kc,lo=lidL(a)+.10*eyeK.z*kc;
  float ao=${o.lids ? 'mix(.16,1.,smoothstep(-.02,.36,up-el))*mix(.45,1.,smoothstep(-.02,.17,el-lo))*mix(.55,1.,smoothstep(1.02,.62,abs(a)))' : 'mix(.45,1.,smoothstep(.1,.7,q.z))'};vec3 alb=mix(sc,ic,im);
  vec2 j=shJ();vec3 L,c=vec3(0.);vec3 w=vec3(.35,.26,.22);vec3 E=lampE(vP,L);float vis=exp(-lampTh(vP,N,j)*90.);float nl=dot(N,L);
  float caus=im*pow(sat(dot(normalize(q-gz*ca+1e-4),-(transpose(M3)*L)*vec3(s,1,1))*.5+.62),2.)*1.5;c+=E*vis*alb*max(nl+w,vec3(0.))/((1.+w)*(1.+w))/PI*ao*(1.+caus);
  c+=MOONC*exp(-moonTh(vP,N,j.yx)*90.)*alb*max(dot(N,uMoonDir.xyz),0.)/PI*ao;
  L=uDomeDir.xyz;c+=uDomeCol.rgb*exp(-domeTh(vP,N,j)*60.)*alb*max(dot(N,L)+.3,0.)/1.69/PI*ao;E=bounceE(vP,L);c+=E*alb*max(dot(N,L)+.3,0.)/1.69/PI*ao;
  c+=alb*mix(uAmbDn.rgb,uAmbUp.rgb,.5+.5*N.y)*.6*ao+alb*fillE(N)*1.12*ao*(1.+.8*im);
  vec3 Nc=normalize(M3*(fromEye3(cn,s)-fromEye3(vec3(0.),s)));vec3 R=reflect(-V,Nc);float nv=max(dot(Nc,V),0.),fr=.028+.97*pow(1.-nv,5.);float lm=${o.lids ? 'smoothstep(-.01,.07,up-el)*smoothstep(-.01,.05,el-lo)' : '1.'};
  L=normalize(uLampPos.xyz-vP);E=lampE(vP,L);c+=min(E,vec3(6.))*vis*.46*smoothstep(.9905,.9975,dot(R,L))*lm*im;
  vec3 El=normalize(uEyl.xyz);float el_=dot(R,El);c+=vec3(1.,.90,.78)*uEyl.w*(smoothstep(.950,.978,el_)*smoothstep(IR*1.42,IR*1.10,ang)*lm+.022*smoothstep(.70,.98,el_)*lm*im);
  vec3 E2=normalize(reflect(-El,-uCamF.xyz)*vec3(1.)+vec3(0.));c+=vec3(1.,.80,.60)*uEyl.w*.030*smoothstep(.62,1.,dot(R,E2))*lm*im;
  c+=skyRad(R,.12)*fr*2.2*ao*lm;o=vec4(c,1.);}`
    }));
    E.set = (f, a, scale) => {
      a = a || {}; const b = a.blink || 0, l = a.look || [0, 0]; UE.eyeK = [a.blinkL === undefined ? b : a.blinkL, a.blinkR === undefined ? b : a.blinkR, a.squint || 0, 0]; const M = K.m4(f, scale || 1);
      E.items.forEach((e, i) => { const s = i ? -1 : 1, y = l[0] * D * s - o.yaw + .045, p = l[1] * D; e.U.M = M; e.U.eyeK = UE.eyeK; e.U.gaze = [Math.sin(y) * Math.cos(p), Math.sin(p), Math.cos(y) * Math.cos(p)]; const c = U.pt(f, U.mul([o.c[0] * s, o.c[1], o.c[2]], typeof scale === 'number' ? scale : 1)); e.bs = () => [...c, r * 1.2]; });
      if (o.on) { const h = typeof o.on === 'function' ? o.on() : o.on; h.U.eyeK = UE.eyeK; }
    };
    return E;
  };

  // ---------------------------------------------------------------- cloth and any other parametric surface
  /* K.surface(name, { surf: 'vec3 surf(vec2 uv){...}' uv 0..1, world or rest space, grid: [nu,nv], uv: [metres across, metres along], uniforms, glsl, mat }) .at(frame) optional */
  K.surface = function (name, o) {
    const [nu, nv] = o.grid || [160, 120], g = U.grid(nu, nv), U_ = Object.assign({ M: U.m4(U.I()) }, o.uniforms || {}), sc = o.uv || [1, 1];
    const it = F.item({
      name, defs: o.world ? ['WORLD'] : [], vis: o.vis, cast: o.cast === undefined ? 'mld' : o.cast, geo: G.geo({ attrs: { aUV: [g.uv, 2] }, index: g.ix }), U: U_, bs: o.bs ? () => o.bs(K.P) : () => [0, 0, 0, 50],
      vs: `#include <vert>
${K.decl(o.uniforms)}${o.glsl || ''}
${o.surf}
in vec2 aUV;uniform mat4 M;out vec3 vP,vN,vO,vNo,vT;out mat3 vR;out vec4 vX;out vec2 vUV;out float vA;
void main(){vec3 p=surf(aUV);
#ifdef SHADOW
gl_Position=uVP*(M*vec4(p,1.));return;
#endif
vec2 e=vec2(.6/${num(nu)},.6/${num(nv)});vec3 a=surf(aUV+vec2(e.x,0.))-surf(aUV-vec2(e.x,0.)),b=surf(aUV+vec2(0.,e.y))-surf(aUV-vec2(0.,e.y));vec3 n=cross(b,a);n=dot(n,n)>1e-20?normalize(n):vec3(0,1,0);
vec3 h=normalize(cross(b,a)+1e-9);float cv=dot(surf(aUV+e*vec2(4.,0.))+surf(aUV-e*vec2(4.,0.))+surf(aUV+e*vec2(0.,4.))+surf(aUV-e*vec2(0.,4.))-4.*p,h)/max(length(a)+length(b),1e-5);
vP=(M*vec4(p,1.)).xyz;vN=mat3(M)*n;vO=p;vNo=n;vT=mat3(M)*a+1e-6;vR=mat3(M);vX=vec4(aUV,cv,0.);vUV=aUV*vec2(${num(sc[0])},${num(sc[1])});vA=clamp(1.-abs(cv)*.35,.4,1.);gl_Position=uVP*vec4(vP,1.);}`,
      fs: K.matFrag(o)
    });
    it.at = (f, s) => { U_.M = K.m4(f, s === undefined ? 1 : s); return it; }; return it;
  };
  /* a sleeve or trouser leg: K.tube(name, { rad: 12 radii from top to bottom, mat }) then .set(shoulder, elbow, wrist, { bend 0..1, drape, cuff }) ; creases gather where it folds */
  K.tube = function (name, o) {
    const g = U.grid(96, 150), rad = new Float32Array(12); (o.rad.length === 12 ? o.rad : Array.from({ length: 12 }, (_, i) => { const x = i / 11 * (o.rad.length - 1), j = Math.min(Math.floor(x), o.rad.length - 2); return U.lerp(o.rad[j], o.rad[j + 1], x - j); })).forEach((v, i) => rad[i] = v); const mr = Math.max(...rad), k0 = o.folds === undefined ? 1 : o.folds;
    const it = F.item({
      name, vis: o.vis, geo: G.geo({ attrs: { aUV: [g.uv, 2] }, index: g.ix }), U: Object.assign({ rng: o.range || [-.1, 1.0, 0, 0], rad, jA: [0, 0, 0, 0], jB: [0, 0, 0, 0], jC: [0, 0, 0, 0], foldA: [0, 0, 0, 0] }, o.uniforms || {}),
      vs: `#include <vert>
uniform vec4 jA,jB,jC,foldA,rng;uniform vec4 rad[3];
#define KR ${num(mr / .09)}
vec3 cen(float s,out vec3 T){vec3 du=jB.xyz-jA.xyz,df=jC.xyz-jB.xyz;float Lu=length(du),Lf=length(df);du/=Lu;df/=Lf;float a=min(.075*KR,.45*min(Lu,Lf));s*=Lu+Lf;if(s<Lu-a){T=du;return jA.xyz+du*s;}if(s>Lu+a){T=df;return jB.xyz+df*(s-Lu);}
  float t=(s-Lu+a)/(2.*a);vec3 p0=jB.xyz-du*a,p2=jB.xyz+df*a;T=normalize(mix(du,df,t));return mix(mix(p0,jB.xyz,t),mix(jB.xyz,p2,t),t);}
float radAt(float u){float x=clamp((u+.1)/1.1,0.,1.)*11.;int i=min(int(x),10);float f=x-float(i);float a=rad[i/4][i%4],b=rad[(i+1)/4][(i+1)%4];int h=max(i-1,0),k=min(i+2,11);float z=rad[h/4][h%4],c=rad[k/4][k%4];return ${o.cap ? 'sqrt(sat((u-rng.x)/.07)*(2.-sat((u-rng.x)/.07)))*sqrt(sat((rng.y-u)/.07)*(2.-sat((rng.y-u)/.07)))*' : ''}.5*(2.*a+(b-z)*f+(2.*z-5.*a+4.*b-c)*f*f+(3.*a-z-3.*b+c)*f*f*f);}
float tubeFold(float u,float th){float Lu=length(jB.xyz-jA.xyz),ue=Lu/(Lu+length(jC.xyz-jB.xyz));float ci=cos(th),bend=foldA.x;vec3 q=vec3(ci,sin(th),u*3.4+jA.w);float a=n3l(q*1.15+jA.w,0.).x,b=n3l(q*vec3(1.8,1.8,1.3)+5.,0.).y;float d=u-ue,h=.0055*a;
  h+=.0150*bend*g1(d,.135)*sat(.42+.58*ci)*(pow(.5+.5*sin(d*66.+a*2.0+sin(th)*1.1),1.35)-.46)+.0055*(.4+bend)*g1(d+.02,.23)*(pow(.5+.5*sin(d*37.+th+b*2.6),1.5)-.4);
  h+=.0120*max(bend-.35,0.)*g1(d-.13,.17)*(pow(.5+.5*sin(d*47.+th*.9+a*3.0+b*1.8),1.5)-.42)*(.62-.38*ci)+.0060*foldA.y*g1(u-.20,.17)*(pow(.5+.5*sin(u*44.-th*1.6+a*2.6),1.4)-.42);
  h+=.0080*foldA.z*g1(u-.875,.085)*(pow(.5+.5*sin(u*96.+sin(th*2.+jA.w)*1.1+b*2.4),1.3)-.42);return h*KR*foldA.w;}
vec3 tube(float u,float th,out float f){vec3 T;vec3 c=cen(u,T);vec3 k=cross(jB.xyz-jA.xyz,jC.xyz-jB.xyz);k=dot(k,k)>1e-10?normalize(k):normalize(cross(T,vec3(0,0,1)));vec3 in_=normalize(cross(k,T));f=tubeFold(u,th);return c+(in_*cos(th)+k*sin(th))*(radAt(u)+f);}
in vec2 aUV;out vec3 vP,vN,vO,vNo,vT;out mat3 vR;out vec4 vX;out vec2 vUV;out float vA;
void main(){float u=mix(rng.x,rng.y,aUV.y),th=(aUV.x*2.-1.)*PI,f,g;vec3 p=tube(u,th,f);
#ifdef SHADOW
gl_Position=uVP*vec4(p,1.);return;
#endif
vec3 a=tube(u,th+.03,g)-tube(u,th-.03,g),b=tube(u+.008,th,g)-tube(u-.008,th,g);vec3 n=normalize(cross(b,a));vec3 T;vec3 c=cen(u,T);if(dot(n,p-c)<0.)n=-n;
vP=p;vN=n;vO=vec3(th*radAt(u),u*(length(jB.xyz-jA.xyz)+length(jC.xyz-jB.xyz)),jA.w);vNo=n;vT=normalize(a);vR=mat3(1.);vX=vec4(u,th,f,0.);vUV=vO.xy;vA=smoothstep(-.020*KR,.004*KR,f);gl_Position=uVP*vec4(p,1.);}`,
      fs: K.matFrag(o)
    });
    it.set = (a, b, c, q) => { q = q || {}; const d = Math.acos(U.clamp(U.dot(U.norm(U.sub(b, a)), U.norm(U.sub(c, b))), -1, 1)); it.U.jA = [...a, o.seed || 1.3]; it.U.jB = [...b, 0]; it.U.jC = [...c, 0]; it.U.foldA = [q.bend === undefined ? U.clamp(d / 1.6, 0, 1.2) : q.bend, q.drape === undefined ? .6 : q.drape, q.cuff === undefined ? .8 : q.cuff, k0]; it.bs = () => [...b, Math.max(U.len(U.sub(a, b)), U.len(U.sub(c, b))) + mr * 1.5]; }; return it;
  };

  // ---------------------------------------------------------------- lathe-turned and bent parts: metal, wood, porcelain, glass
  /* K.mesh(name, m => { m.lathe([[r,y],...], kind); m.pipe([[x,y,z],...], radius, kind, closed); m.box([cx,cy,cz],[hx,hy,hz], kind) }, { mat (x.x = kind), glass: true }) .at(frame, scale) */
  const builder = () => {
    const V = [], N = [], E = [], I = [], m = { V, N, E, I };
    m.lathe = (P, kind, seg) => { seg = seg || 72; for (let i = 0; i < P.length - 1; i++) { const nr = (a, b) => { const d = [b[0] - a[0], b[1] - a[1]], l = Math.hypot(d[0], d[1]) || 1; return [-d[1] / l, d[0] / l]; }, n = nr(P[i], P[i + 1]), av = q => { if (!q) return n; const c = q[0] * n[0] + q[1] * n[1]; if (c < .55) return n; const s = [q[0] + n[0], q[1] + n[1]], l = Math.hypot(s[0], s[1]); return [s[0] / l, s[1] / l]; }, n0 = av(i ? nr(P[i - 1], P[i]) : null), n1 = av(i < P.length - 2 ? nr(P[i + 1], P[i + 2]) : null), b = V.length / 3; for (let k = 0; k <= seg; k++) { const a = k / seg * TAU, c = Math.cos(a), s = Math.sin(a); for (const [p, q] of [[P[i], n0], [P[i + 1], n1]]) { V.push(p[0] * c, p[1], p[0] * s); N.push(q[0] * c, q[1], q[0] * s, 1); E.push(kind || 0, a, p[1], 0); } } for (let k = 0; k < seg; k++) { const a = b + k * 2; I.push(a, a + 1, a + 2, a + 1, a + 3, a + 2); } } return m; };
    m.pipe = (pts, r, kind, closed, n) => { const b = V.length / 3, q = 14; n = n || Math.max(12, pts.length * 9); let ref = null; const rf = typeof r === 'function' ? r : () => r; for (let i = 0; i <= n; i++) { const u = i / n, o = U.crv(pts, u, closed), T = U.norm(U.sub(U.crv(pts, closed ? u + .004 : Math.min(u + .01, 1), closed), U.crv(pts, closed ? u - .004 : Math.max(u - .01, 0), closed))); if (!ref) ref = Math.abs(T[1]) < .9 ? [0, 1, 0] : [0, 0, 1]; const e = U.norm(U.cross(T, ref)), f = U.cross(T, e); ref = U.norm(U.cross(e, T)); for (let k = 0; k < q; k++) { const a = k / q * TAU, d = U.add(U.mul(e, Math.cos(a)), U.mul(f, Math.sin(a))); V.push(...U.mad(o, d, rf(u))); N.push(...d, 1); E.push(kind || 0, u, a, 0); } } for (let i = 0; i < n; i++) for (let k = 0; k < q; k++) { const a = b + i * q + k, c = b + i * q + (k + 1) % q; I.push(a, c, a + q, c, c + q, a + q); } return m; };
    m.turn = (P, kind, seg) => m.lathe(Array.from({ length: P.length * 8 }, (_, i) => { const q = U.crv(P.map(p => [p[0], p[1], 0]), i / (P.length * 8 - 1)); return [Math.max(q[0], .0002), q[1]]; }), kind, seg);
    m.ring = (r, y, t, kind) => m.pipe(Array.from({ length: 24 }, (_, i) => [Math.cos(i / 24 * TAU) * r, y, Math.sin(i / 24 * TAU) * r]), t, kind, true, 72);
    m.box = (c, h, kind) => { for (let a = 0; a < 3; a++) for (const s of [1, -1]) { const u = (a + 1) % 3, v = (a + 2) % 3, b = V.length / 3; for (const [p, q] of [[-1, -1], [1, -1], [1, 1], [-1, 1]]) { const w = [0, 0, 0], n = [0, 0, 0]; w[a] = s * h[a]; w[u] = p * h[u]; w[v] = q * h[v]; n[a] = s; V.push(w[0] + c[0], w[1] + c[1], w[2] + c[2]); N.push(...n, 1); E.push(kind || 0, p, q, 0); } I.push(b, b + 1, b + 2, b, b + 2, b + 3); } return m; };
    return m;
  };
  const SV = `#include <vert>
in vec3 aPos;in vec4 aNor;in vec4 aExt;uniform mat4 M;out vec3 vP,vN,vO,vNo,vT;out mat3 vR;out vec4 vX;out vec2 vUV;out float vA;
void main(){vP=(M*vec4(aPos,1.)).xyz;vN=mat3(M)*aNor.xyz;vO=aPos;vNo=aNor.xyz;vT=mat3(M)*cross(vec3(0,1,0),aNor.xyz)+1e-5;vR=mat3(M)/length(M[0].xyz);vX=aExt;vUV=aExt.yz;vA=1.;gl_Position=uVP*vec4(vP,1.);}`;
  K.mesh = function (name, f, o) {
    o = o || {}; const m = builder(); f(m); let rad = 0; const mn = [1e9, 1e9, 1e9], mx = [-1e9, -1e9, -1e9]; m.V.forEach((v, i) => { const c = i % 3; mn[c] = Math.min(mn[c], v); mx[c] = Math.max(mx[c], v); }); const cen = U.lerp3(mn, mx, .5); rad = U.len(U.sub(mx, mn)) / 2;
    const geo = G.geo({ attrs: { aPos: [f3(m.V), 3], aNor: [f3(m.N), 4], aExt: [f3(m.E), 4] }, index: new Uint32Array(m.I) }), U_ = Object.assign({ M: U.m4(U.I()) }, o.uniforms || {}); let it, fr = U.I(), sc = 1;
    if (o.glass) { U_.gT = o.tint || [1, 1, 1]; F.sprites.push(it = { name, U: U_, vis: o.vis, geo, prog: G.prog(name, `#include <vert>
in vec3 aPos;in vec4 aNor;uniform mat4 M;out vec3 vP,vN,vO;void main(){vP=(M*vec4(aPos,1.)).xyz;vN=mat3(M)*aNor.xyz;vO=aPos;gl_Position=uVP*vec4(vP,1.);}`, `#include <surfFrag>
#include <depthTest>
in vec3 vP,vN,vO;uniform vec3 gT;out vec4 o;
void main(){float zc=dot(vP-uEye.xyz,uCamF.xyz);if(sceneZ()<zc-.001)discard;vec3 N=normalize(vN),V=normalize(uEye.xyz-vP);bool bk=dot(N,V)<0.;if(bk)N=-N;float nv=dot(N,V),fr=.04+.96*pow(1.-nv,5.);vec3 R=reflect(-V,N);
  vec3 c=skyRad(R,.05)*fr*(bk?.5:1.6);vec3 L=uMoonDir.xyz,H=normalize(L+V);c+=uMoonCol.rgb*dGGX(sat(dot(N,H)),.012)*.02*(bk?0.:1.);vec3 E=lampE(vP,L);H=normalize(L+V);c+=min(E,vec3(8.))*dGGX(sat(dot(N,H)),.014)*.012;
  float rim=pow(1.-nv,2.6);c+=(uFogB.rgb*1.2+min(E,vec3(4.))*.05+uAmbUp.rgb)*rim*gT;c+=uEyl.w*vec3(1.,.95,.88)*smoothstep(.90,.985,dot(R,uEyl.xyz))*(bk?.12:.55)*(.35+fr);o=vec4(c,mix(.03,.22,rim));}`) }); }
    else it = F.item({ name, geo, U: U_, defs: o.world ? ['WORLD'] : [], vis: o.vis, cast: o.cast === undefined ? 'mld' : o.cast, vs: SV, fs: K.matFrag(o) });
    it.at = (g, s) => { fr = g; sc = s === undefined ? 1 : s; U_.M = K.m4(g, sc); return it; }; it.bs = () => [...U.pt(fr, U.mul(cen, typeof sc === 'number' ? sc : 1)), rad * (typeof sc === 'number' ? sc : Math.max(...sc)) + .01]; return it;
  };

  // ---------------------------------------------------------------- light you can see
  // K.flame({ h: height in metres }) .set(base point, brightness, [lean x, lean z]). Put key.pos at its middle
  K.flame = function (o) {
    o = Object.assign({ h: .053 }, o || {}); const k = o.h / .053, it = { name: 'flame', vis: o.vis, U: { fb: [0, 0, 0, k], fl: [0, 0, 1, 1] }, geo: G.geo({ attrs: {}, count: 4, mode: G.gl.TRIANGLE_STRIP }),
      prog: G.prog('flame', `#include <vert>
uniform vec4 fb;out vec3 vP;
void main(){vec2 q=vec2(float(gl_VertexID&1)*2.-1.,float(gl_VertexID>>1)*2.-1.);vec3 c=fb.xyz+vec3(0.,.0295*fb.w,0.);vP=c+uCamR.xyz*q.x*.032*fb.w+uCamU.xyz*q.y*.048*fb.w;gl_Position=uVP*vec4(vP,1.);}`, `#include <surfFrag>
#include <depthTest>
in vec3 vP;uniform vec4 fb,fl;out vec4 o;
vec2 dens(vec3 p,out float h){float L=.0530*fl.w;h=p.y/L;if(h<-.05||h>1.05)return vec2(0.);float t=uTim.x;vec2 sw=fl.xy*h*h+vec2(n3l(vec3(t*1.9,h*1.3,3.),0.).x,n3l(vec3(t*1.7,h*1.3,9.),0.).y)*.0065*h*h+vec2(n3l(vec3(t*4.6,h*2.8-t*5.,1.),0.).x,0.)*.0022*h;
  float R=.0112*pow(clamp(h*1.25+.02,0.,1.),.50)*pow(clamp(1.-h,0.,1.),.62)*1.32;float r=length(p.xz-sw);float e=r/max(R,1e-4);return vec2(smoothstep(1.,.62,e),smoothstep(.62,.0,e));}
void main(){vec3 d=normalize(vP-uEye.xyz);float zc=dot(vP-uEye.xyz,uCamF.xyz);if(sceneZ()<zc-.012*fb.w)discard;vec3 ro=(vP-fb.xyz)/fb.w;float j=fract(ign(gl_FragCoord.xy)+uTim.y*.618);vec3 c=vec3(0.);
  for(int i=0;i<16;i++){float s=((float(i)+j)/16.-.5)*.036;vec3 p=ro+d*s;float h;vec2 q=dens(p,h);if(q.x<=0.)continue;vec3 k=mix(vec3(1.,.300,.040),vec3(1.,.660,.225),smoothstep(.0,.75,q.y));k=mix(k,vec3(.95,.55,.16),smoothstep(.6,1.,h)*.4);float base=smoothstep(.26,.05,h);k=mix(k,vec3(.10,.22,.85)*.55,base*(1.-q.y*.7));c+=k*q.x*mix(.35,1.,smoothstep(.08,.35,h))*(.55+1.1*q.y);}
  o=vec4(c*13.5*fl.z,0.);}`) };
    F.sprites.push(it); it.set = (p, b, lean) => { it.U.fb = [...p, k]; it.U.fl = [lean ? lean[0] : 0, lean ? lean[1] : 0, b === undefined ? 1 : b, 1]; }; return it;
  };
  // K.glow({ color, r }) .set(point, brightness, radius) : a soft ball of light (firefly, bulb, star, magic). Put key.pos on it to make it really light the scene
  K.glow = function (o) {
    o = Object.assign({ color: [1, .62, .25], r: .05, core: .22 }, o || {}); const it = { name: 'glow', vis: o.vis, U: { gp_: [0, 0, 0, o.r], gc_: [...o.color, 1] }, geo: G.geo({ attrs: {}, count: 4, mode: G.gl.TRIANGLE_STRIP }), prog: G.prog('glow', `#include <vert>
uniform vec4 gp_;out vec2 vQ;out float vZ;void main(){vQ=vec2(float(gl_VertexID&1)*2.-1.,float(gl_VertexID>>1)*2.-1.);vec3 P=gp_.xyz+(uCamR.xyz*vQ.x+uCamU.xyz*vQ.y)*gp_.w;vZ=dot(P-uEye.xyz,uCamF.xyz);gl_Position=uVP*vec4(P,1.);}`, `#include <frame>
#include <util>
#include <depthTest>
in vec2 vQ;in float vZ;uniform vec4 gp_,gc_;out vec4 o;void main(){float r=length(vQ);if(r>1.)discard;float k=smoothstep(-gp_.w*.3,gp_.w*.2,sceneZ()-vZ);float a=pow(1.-r,2.6)*.55+${num(1)}*exp(-r*r/(${num(o.core)}*${num(o.core)}*.35))*6.;o=vec4(gc_.rgb*a*gc_.w*k*smoothstep(1.,.8,r),0.);}`) };
    F.sprites.push(it); it.set = (p, b, r) => { it.U.gp_ = [...p, r || o.r]; it.U.gc_ = [...o.color, b === undefined ? 1 : b]; }; return it;
  };

  // ---------------------------------------------------------------- lettering and logos in real depth
  /* const L = K.glyph('logo', 'HELLO', { font: '900 200px sans-serif' })  or  K.glyph('logo', (ctx, w, h) => { draw in black on a 1024 x 512 canvas }, { w: 1024, h: 512 })
     then in a map: float d = logo(p.xy)  = signed distance, letters are 1 unit wide in total (L.aspect = height / width). Extrude: smax(d*W, abs(p.z)-depth, bevel) with p.xy/W */
  K.glyph = function (name, what, o) {
    o = Object.assign({ font: '900 260px "Arial Black", "Helvetica Neue", Arial, sans-serif', w: 1024, h: 512, pad: 24 }, o || {}); const cv = document.createElement('canvas'); let w = o.w, h = o.h, x = cv.getContext('2d', { willReadFrequently: true });
    if (typeof what === 'string') { x.font = o.font; if (o.spacing) x.letterSpacing = o.spacing; const m = x.measureText(what), px = parseFloat((o.font.match(/(\d+(\.\d+)?)px/) || [0, 200])[1]); w = Math.ceil(m.width) + 2 * o.pad; h = Math.ceil(px * 1.25) + 2 * o.pad; } const k = Math.min(1, 1600 / w); w = Math.round(w * k); h = Math.round(h * k); cv.width = w; cv.height = h; x.fillStyle = '#fff'; x.fillRect(0, 0, w, h); x.scale(k, k); x.fillStyle = '#000';
    if (typeof what === 'string') { x.font = o.font; if (o.spacing) x.letterSpacing = o.spacing; x.textBaseline = 'middle'; x.fillText(what, o.pad, h / k / 2); } else what(x, w / k, h / k);
    const im = x.getImageData(0, 0, w, h).data, INF = 1e10, a = new Float64Array(w * h), b = new Float64Array(w * h); for (let i = 0; i < w * h; i++) { const c = 1 - im[i * 4] / 255; a[i] = c >= 1 ? 0 : c <= 0 ? INF : Math.max(0, .5 - c) ** 2; b[i] = c >= 1 ? INF : c <= 0 ? 0 : Math.max(0, c - .5) ** 2; }
    const d1 = (f, n) => { const d = new Float64Array(n), v = new Int32Array(n), z = new Float64Array(n + 1); let q = 0; z[0] = -INF; z[1] = INF; for (let i = 1; i < n; i++) { let s; do { const r = v[q]; s = (f[i] - f[r] + i * i - r * r) / (i - r) / 2; } while (s <= z[q] && --q > -1); q++; v[q] = i; z[q] = s; z[q + 1] = INF; } q = 0; for (let i = 0; i < n; i++) { while (z[q + 1] < i) q++; const r = v[q]; d[i] = f[r] + (i - r) * (i - r); } return d; };
    const edt = g => { for (let i = 0; i < w; i++) { const c = new Float64Array(h); for (let j = 0; j < h; j++) c[j] = g[j * w + i]; const r = d1(c, h); for (let j = 0; j < h; j++) g[j * w + i] = r[j]; } for (let j = 0; j < h; j++) g.set(d1(g.slice(j * w, j * w + w), w), j * w); }; edt(a); edt(b);
    const T = f3(w * h * 4); for (let j = 0; j < h; j++) for (let i = 0; i < w; i++) T[((h - 1 - j) * w + i) * 4] = (Math.sqrt(a[j * w + i]) - Math.sqrt(b[j * w + i])) / w; G.globals['t_' + name] = G.tex(w, h, { f: 'rgba32f', data: T }); const asp = h / w;
    return { aspect: asp, glsl: `uniform sampler2D t_${name};float ${name}(vec2 p){vec2 u=p*vec2(1.,${num(1 / asp)})+.5;vec2 c=clamp(u,.002,.998);return textureLod(t_${name},c,0.).r+length((u-c)*vec2(1.,${num(asp)}));}\n` };
  };
})();

``````

</details>

<details>
<summary>kit/engine/people.js</summary>

``````js
'use strict';
/* People: a sculpted, ageable face, groomed hair and beards, clothes that fold and swing, boots, hands, a lantern.
   KIT.person({...}) puts a whole costumed figure on a RIG.walk / RIG.stand skeleton. Every piece can also be used alone.
   All sizes are for a figure of size 1 (about 1.5 m, storybook proportions); the size of the rig scales everything. */
(function () {
  const G = window.G, U = window.U, F = window.F, K = window.KIT, R = window.RIG, C = G.chunks, D = U.D, TAU = Math.PI * 2, num = K.num, v3 = K.v3, f3 = a => new Float32Array(a);
  const un = (f, k) => U.at(U.mul(f.o, 1 / k), f), big = (f, k) => U.frame(f.o, U.mul(f.x, k), U.mul(f.y, k), U.mul(f.z, k)), HC = [0, .118, .012]; // HC: from the neck joint to the middle of the face
  const PROF = [.46, .80, 1, 1.05, 1.0, .84, .58, .20];

  // ---------------------------------------------------------------- face
  /* K.face({ skin, age 0..1, jaw, chin, cheek, nose, brow, ears, earTip, blush, lash, lip:[r,g,b], scalp:[r,g,b], eyes:{...} }) ; numbers are factors round 1
     .set(headJointFrame, { blink, smile 0..1, brow -1..1, look:[yaw,pitch] }, size) */
  K.face = function (o) {
    o = Object.assign({ name: 'face', skin: [.665, .415, .305], age: .4, jaw: 1, chin: 1, cheek: 1, nose: 1, brow: 1, ears: 1, earTip: 0, blush: .7, lash: .5, lip: null, lips: .8, scalp: null, neck: 1 }, o || {});
    if (!o.lip) o.lip = U.lerp3(o.skin, [.50, .12, .11], .62); const E = K.eyes(Object.assign({}, o.eyes || {})), f = num, ey = E.o, g = o;
    const part = K.part(o.name, {
      box: [[-.186 - .03 * g.earTip, -.225, -.170], [.186 + .03 * g.earTip, .230 + .02 * g.earTip, .235]], h: .00135, ao: .055, open: true, uniforms: { eyeK: [0, 0, 0, 0], faceK: [.6, 0, 0, 0] },
      glsl: E.glsl, map: `vec4 map(vec3 p){
  vec3 q=vec3(abs(p.x),p.y,p.z),qs=vec3(sqrt(p.x*p.x+.00016),p.y,p.z);
  float d=ell(p,vec3(0.,.052,-.012),vec3(.150,.168,.148));d=smin(d,ell(p,vec3(0.,-.058,.006),vec3(${f(.146 * g.jaw)},.112,.124)),.07);
  d=smin(d,ell(qs,vec3(${f(.083 * U.lerp(1, g.jaw, .5))},-.038,.090),vec3(.0600,.0545,.0565)*${f(U.lerp(1, g.cheek, .8))}),.034);
  d=smin(d,ell(p,vec3(0.,-.096,.100),vec3(.060,.040,.046)),.030);d=smin(d,sph(p,vec3(0.,${f(-.146 - .012 * (g.chin - 1))},.078),${f(.040 * U.lerp(1, g.chin, .6))}),.045);
  d=smin(d,cone(p,vec3(0.,-.10,-.03),vec3(0.,-.26,-.045),${f(.095 * g.neck)},${f(.10 * g.neck)}),.05);d=smin(d,cap(qs,vec3(.028,.071,.121),vec3(.094,.062,.090),${f(.0205 * g.brow)}),.040);
  float lid;d=lids(d,p,lid);
  {float s=p.x<0.?-1.:1.;vec3 e=toEye3(p,s);float r=length(e),az=atan(e.x,e.z),el=asin(clamp(e.y/max(r,1e-4),-1.,1.));vec2 o=vec2(az-1.,el+.07);float rr=length(o),t=atan(o.y,max(o.x,.001)),l=0.;for(int i=0;i<3;i++)l=max(l,g1(t+.60-float(i)*.56,.17));d+=${f(.0008 * g.age)}*l*smoothstep(.12,.30,rr)*smoothstep(.62,.30,rr)*smoothstep(0.,.1,o.x);}
  {const float ns=${f(g.nose)};vec3 c=vec3(0.,-.010,.128),pn=(p-c)/ns+c,qn=(q-c)/ns+c,qm=(qs-c)/ns+c;float n=cone(pn,vec3(0.,.040,.110),vec3(0.,-.004,.142),.0125,.0190);n=smin(n,ell(pn,vec3(0.,-.0245,.1600),vec3(.0410,.0375,.0375)*${f(U.lerp(.72, 1, g.age))}),.020);
   n=smin(n,ell(qm,vec3(.0290,-.0320,.1420),vec3(.0190,.0170,.0210)*${f(U.lerp(.80, 1, g.age))}),.012);n=smax(n,-ell(qn,vec3(.0125,-.0560,.155),vec3(.0075,.0075,.0095)),.007);d=smin(d,n*ns,.0150);}
  vec3 m=p-vec3(0.,-.1060+2.6*p.x*p.x*(1.-110.*p.x*p.x),0.);float zf=.1450-2.4*p.x*p.x;float lip=ell(vec3(m.x,m.y+.0088,p.z-zf+.0070),vec3(0.),vec3(.0380,.0088,.0112)*${f(g.lips)});d=smin(d,lip,.0080);
  float lp2=ell(vec3(q.x-.009,m.y-.0070,p.z-zf+.0080),vec3(0.),vec3(.0250,.0062,.0100)*${f(g.lips)});d=smin(d,lp2,.0070);
  float slit=length(vec2(m.y,max(zf+.003-p.z,0.)*.35+max(p.z-zf-.02,0.)))-.0010;slit=max(slit,abs(p.x)-.0430);d=smax(d,-slit,.0045);{vec3 c=q-vec3(.0465,-.1015,.1270);d+=.0022*exp(-dot(c,c)/(.0090*.0090));}
  vec3 ea=q-vec3(.1505,.002,-.012);ea.xz*=r2(-.42);ea.xy*=r2(.10);ea/=${f(g.ears)};float er=ell(ea,vec3(.004,0.,0.),vec3(.0125,.0400,.0270));${g.earTip ? `er=smin(er,cone(ea,vec3(.004,.020,-.004),vec3(.022,${f(.040 + .065 * g.earTip)},-.022),.016,.003),.018);` : ''}er=smax(er,-ell(ea,vec3(.0150,.004,.0035),vec3(.0100,.0255,.0160)),.006);er=smin(er,ell(ea,vec3(.004,-.030,.004),vec3(.0100,.0130,.0115)),.008);d=smin(d,er*${f(g.ears)},.012);
  float bl=g1(length(q-vec3(.090,-.034,.128)),.047)+g1(length(p-vec3(0.,-.026,.196)),.038)*.95+g1(length(q-vec3(.156,0.,0.)),.045)*.9;
  return vec4(d,bl,max(smoothstep(.0030,-.0010,lip-.0008)*smoothstep(.0045,-.0005,m.y),smoothstep(.0028,-.0010,lp2)*smoothstep(-.0020,.0010,m.y)),lid);}`,
      deform: `vec3 deform(vec3 p){float s=p.x<0.?-1.:1.,sm=faceK.x-.6;vec3 q=vec3(abs(p.x),p.yz),dl=q-vec3(.080,-.046,.115);float k=exp(-dot(dl,dl)/.0025);p+=vec3(s*.0028,.0072,.0026)*k*sm;dl=q-vec3(.0440,-.1030,.130);k=exp(-dot(dl,dl)/.000676);p+=vec3(s*.0058,.0075,-.0010)*k*sm;
 dl=(q-vec3(.056,.070,.125))*vec3(1.,1.,.7);p.y+=.0070*exp(-dot(dl,dl)/.001156)*faceK.y;dl=(q-vec3(.026,.076,.132))*vec3(1.,1.,.7);p.y+=.0048*exp(-dot(dl,dl)/.000576)*faceK.y;return blinkK(p,eyeK);}`,
      mat: `vec3 q=o;float ax=abs(o.x),nose=g1(length(o-vec3(0.,-.03,.19)),.05),age=${f(g.age)};vec4 b2=n3(o*82.+3.);skin(m,N,s,${v3(g.skin)},sat(x.x)*${f(g.blush)});vec3 gg=vec3(0.);
  {float wv=n3(vec3(o.x*22.,o.y*9.,3.)).x*.0030,fh=0.;for(int i=0;i<3;i++){float yl=.0985+float(i)*.0125-1.1*ax*ax+wv*(float(i)-.6),d=o.y-yl;fh+=(d/.0016)*exp(-d*d/(.0016*.0016))*(.55-.13*float(i));}gg.y+=fh*.42*age*smoothstep(.085,.035,ax)*smoothstep(.06,.10,o.z);}
  float sg=o.x<0.?-1.:1.;vec3 e=toEye3(o,sg);float er=length(e),az=atan(e.x,e.z),el=asin(clamp(e.y/max(er,1e-4),-1.,1.)),a=clamp(az/LID_AZ,-1.,1.);
  {vec2 oc=vec2(az-.92,el+.10);float rr=length(oc),tt=atan(oc.y,max(oc.x,.001)),cf=0.;for(int i=0;i<4;i++){float d=tt-(-.78+float(i)*.46)+.05*b2.w;cf+=(d/.070)*exp(-d*d/.0049);}gg+=vec3(-.3*sg*sin(tt),cos(tt),0.)*cf*.60*age*smoothstep(.05,.20,rr)*smoothstep(.72,.30,rr)*step(0.,oc.x);
   float ub=(el+.60+.10*az*az)/.052;gg.y+=ub*exp(-ub*ub)*.38*age*smoothstep(.95,.35,abs(az-.05))*smoothstep(EYE_R*1.56,EYE_R*1.17,er);}
  N=bump(N,s,gg);m.alb=mix(m.alb,${v3(U.lerp3(g.skin, [.52, .22, .16], .30))},x.z*.35);m.alb=mix(m.alb,${v3(g.lip)},x.y*.85);m.rough=mix(mix(m.rough,.36,nose),.30,x.y);
  {float ed=el-(lidU(a)+.02);m.alb*=1.-${f(.93 * g.lash)}*x.z*smoothstep(.075,.0,abs(ed))*smoothstep(1.25,.95,abs(az/LID_AZ))*step(er,EYE_R*1.25);}
  ${g.scalp ? `{float ph=atan(ax,o.z);float hl=mix(mix(.130,.075,smoothstep(.5,1.15,ph)),mix(.02,-.085,smoothstep(1.7,2.7,ph)),smoothstep(1.1,1.7,ph))+.006*b2.x;m.alb=mix(m.alb,${v3(U.mul(g.scalp, .55))},smoothstep(-.006,.012,o.y-hl)*(1.-smoothstep(.0,.004,ax-.150)*step(o.y,.05)));}` : ''}`
    });
    const it = { part, eyes: E, o, project: part.sculpt.project };
    it.frame = (h, k) => U.at(U.pt(h, U.mul(HC, k || 1)), h);
    it.shift = (p, a) => { const s = p[0] < 0 ? -1 : 1, q = [Math.abs(p[0]), p[1], p[2]], sm = (a.smile === undefined ? .6 : a.smile) - .6, br = a.brow || 0, r = p.slice(); let k = Math.exp(-((q[0] - .08) ** 2 + (q[1] + .046) ** 2 + (q[2] - .115) ** 2) / .0025); r[0] += s * .0028 * k * sm; r[1] += .0072 * k * sm; r[2] += .0026 * k * sm; k = Math.exp(-((q[0] - .044) ** 2 + (q[1] + .103) ** 2 + (q[2] - .13) ** 2) / .0014); r[0] += s * .005 * k * sm; r[1] += .0062 * k * sm; k = Math.exp(-((q[0] - .056) ** 2 + (q[1] - .07) ** 2 + ((q[2] - .125) * .7) ** 2) / .001156); r[1] += .007 * k * br; k = Math.exp(-((q[0] - .026) ** 2 + (q[1] - .076) ** 2 + ((q[2] - .132) * .7) ** 2) / .000576); r[1] += .0048 * k * br; return r; }; // the muscle moves, for whatever grows on the skin
    it.set = (h, a, k) => { a = it.act = Object.assign({ smile: .6, brow: 0, blink: 0, look: [0, 0] }, a || {}); k = k || 1; const f = it.frame(h, k); part.U.faceK = [a.smile, a.brow, 0, 0]; E.set(f, Object.assign({ squint: U.clamp(a.smile - .6, 0, 1) }, a), k); part.U.eyeK = E.items[0].U.eyeK; part.at(f, k); };
    return it;
  };

  // ---------------------------------------------------------------- what grows on a head. All return lists of locks in face space
  /* K.beardLocks(face, { len: metres below the chin (.05 short .. .22 long), full: .7-1.1, curl: 0..1, seed }) */
  const yTop = U.curve([[0, -.1275], [13, -.1265], [24, -.112], [36, -.094], [50, -.071], [65, -.043], [80, -.006], [98, .040]]);
  K.beardLocks = function (face, o) {
    o = Object.assign({ len: .12, full: 1, curl: .6, seed: 11 }, o || {}); const rnd = U.rng(o.seed * 7717), rr = (a, b) => a + (b - a) * rnd(), q = o.len / .22, jaw = face.o.jaw, L = [], specs = [], roots = [];
    const yBot = U.curve([[0, -.172 - .220 * q], [18, -.170 - .212 * q], [38, -.160 - .186 * q], [58, -.140 - .150 * q], [78, -.105 - .125 * q], [98, -.045 - .135 * q]]), fl = o.full, Rx = U.curve([[-.43, .060], [-.40, .092], [-.36, .124], [-.30, .152], [-.24, .171], [-.18, .180], [-.12, .175], [-.06, .163], [0, .154], [.05, .150]]), Rz = U.curve([[-.43, .214], [-.40, .222], [-.35, .222], [-.30, .212], [-.25, .197], [-.20, .180], [-.16, .163], [-.12, .140], [-.06, .128], [.05, .112]]);
    const wide = y => U.lerp(1, jaw * fl, U.ss(.02, -.08, y)); const env = (ph, y, dep) => { const yy = y < -.17 ? -.17 + (y + .17) / Math.max(q, .35) : y, s = Math.sin(ph * D), c = Math.cos(ph * D), zc = .02 + .10 * U.clamp(-yy - .1, 0, .3), n = U.norm([s, 0, c]); return U.mad([s * Rx(yy) * wide(y), y, zc + c * (U.lerp(.165, Rz(yy), y < -.17 ? U.lerp(.5, 1, Math.min(q, 1)) : 1) * U.lerp(1, fl, .4) - zc)], n, -dep); };
    const rows = [0, .020, .044, .072, .110, .150]; for (let row = 0; row < 6; row++) for (let i = -11; i <= 11; i++) { const st = row === 0 ? 7.6 : 9.4, ph = (i + (row % 2 ? .5 : 0)) * st + rr(-1.9, 1.9), a = Math.abs(ph); if (a > 101) continue; const y0 = yTop(a) - rows[row] * U.lerp(1, .74, U.ss(40, 95, a)) + rr(-.008, .008), room = y0 - yBot(a); if (room < .030) continue; specs.push({ ph, a, y0, len: Math.min(room * rr(.97, 1.07), U.lerp(.176, .124, U.ss(35, 95, a)) * rr(.84, 1.16)), row }); roots.push(...env(ph, Math.max(y0, -.17), 0)); }
    const pr = face.project(f3(roots), { it: 8, h: .004, ao: 0 }), ck = o.curl / .6;
    specs.forEach((s, i) => {
      const root = [pr.pos[i * 3], pr.pos[i * 3 + 1], pr.pos[i * 3 + 2]], nr = [pr.nor[i * 4], pr.nor[i * 4 + 1], pr.nor[i * 4 + 2]], sc = U.clamp(s.len / .15, .35, 1); if (s.y0 < -.17) root[1] = Math.min(root[1], s.y0 + .02);
      const hand = (s.ph > 0 ? 1 : -1) * (rnd() < .78 ? 1 : -1), amp = rr(.0100, .0165) * ck * sc * U.lerp(1, .70, U.ss(45, 95, s.a)), wf = rr(.90, 1.25), wp = rr(-.12, .16), ph1 = s.ph * U.lerp(.95, .84, U.ss(-.15, -.33, s.y0)) + rr(-6, 6), roll = rr(.004, .016) * sc, lift = rr(-.002, .008) * sc, hook = rr(.04, .11), d0 = (s.row === 0 ? .004 : .024) * Math.min(1, .5 + .5 * q), p = [];
      for (let k = 0; k < 8; k++) { const u = k / 7, ph = U.lerp(s.ph, ph1, U.ss(0, 1, u)), y = s.y0 - s.len * (u - hook * Math.pow(u, 5)), w = TAU * (u * wf + wp), g = U.ss(0, .5, u) * (.55 + .75 * u), dep = d0 * (1 - U.ss(.05, .75, u)) - lift * u - .009 * sc * Math.sin(Math.PI * u) - roll * Math.pow(u, 4) + amp * .80 * (Math.cos(w) - Math.cos(TAU * wp)) * g; let e = env(ph, y, dep); e = U.mad(e, [Math.cos(ph * D), 0, -Math.sin(ph * D)], hand * (amp * (Math.sin(w) - Math.sin(TAU * wp)) * g + .013 * sc * Math.pow(u, 4))); const m = s.row < 2 ? U.ss(0, .34, u) : U.ss(-.4, .2, u); if (m < 1) e = U.lerp3(U.mad(root, nr, s.row ? .003 + .02 * u : -.0085 + .060 * u), e, m); p.push(e); }
      const Rk = rr(.0185, .0255) * U.lerp(.72, 1, sc) * U.lerp(1, .80, U.ss(50, 95, s.a)) * (s.row ? 1 : .84); L.push({ kind: 'beard', p, n: U.norm([Math.sin(s.ph * D), .12, Math.cos(s.ph * D)]), r: PROF.map((v, k) => v * Rk * (s.row ? 1 : [2.0, 1.22, 1, 1, 1, 1, 1, 1][k])), flat: rr(.60, .74), cnt: s.row ? 560 : 430, cov: s.row === 0 ? .10 : .75 });
    });
    L.env = env; L.yTop = yTop; L.yBot = yBot; return L;
  };
  K.moustacheLocks = function (face, o) { // size .6 trim .. 1 generous, droop -1 curls up .. 1 hangs down
    o = Object.assign({ size: 1, droop: 0, seed: 5 }, o || {}); const rnd = U.rng(o.seed * 911), rr = (a, b) => a + (b - a) * rnd(), L = [], A = [[.0015, -.0655, .1400], [.0095, -.0840, .1655], [.0330, -.0935, .1710], [.0600, -.1015, .1640], [.0860, -.1040, .1495], [.1080, -.0990, .1350], [.1240, -.0870, .1235], [.1310, -.0710, .1160]], B = [[.0440, -.0690, .1300], [.0570, -.0765, .1495], [.0730, -.0830, .1520], [.0890, -.0870, .1470], [.1035, -.0875, .1385], [.1155, -.0830, .1295], [.1245, -.0735, .1215], [.1295, -.0610, .1155]];
    for (const s of [1, -1]) for (let i = 0; i < 24; i++) { const lay = i < 9 ? 0 : i < 17 ? 1 : 2, u = lay === 0 ? i / 8 : lay === 1 ? (i - 9) / 7 : (i - 17) / 6, back = lay * .8, j = () => rr(-.0042, .0042), up = rr(.3, 1.15) - o.droop * 2.2, ln = rr(.92, 1.07) * U.lerp(.42, 1, U.clamp((o.size - .5) * 2, 0, 1.2)), Rm = rr(.0122, .0165) * U.lerp(.75, 1, o.size); const p = A.map((q, k) => { const w = k / 7, x = Math.min(k * ln, 7), i0 = Math.min(Math.floor(x), 6), a = U.lerp3(A[i0], A[i0 + 1], x - i0), b = U.lerp3(B[i0], B[i0 + 1], x - i0), r = U.lerp3(a, b, u); return [s * (r[0] + j() * (k ? 1 : .3)), r[1] - back * .0085 * U.ss(0, .35, w) + .008 * (up - .7) * w * w - o.droop * .03 * w * w * ln + j() * (k ? 1 : .4), r[2] - back * .0075 + j() * .7]; }); L.push({ kind: 'lip', p, n: U.norm([s * .35, -.12, 1]), r: [.80, .92, 1.08, 1.12, 1.0, .80, .52, .18].map(v => v * Rm), flat: .86, cnt: 400, cov: lay ? .5 : .06 }); }
    return L;
  };
  K.browLocks = function (face, o) { // size .5 fine .. 1 bushy, up = metres higher
    o = Object.assign({ size: .7, up: 0, seed: 3 }, o || {}); const rnd = U.rng(o.seed * 313), rr = (a, b) => a + (b - a) * rnd(), L = [], NB = 30, arc = U.curve([[0, .0800], [.30, .0850], [.60, .0825], [1, .0690]]), R0 = []; for (const s of [1, -1]) for (let i = 0; i < NB; i++) { const u = (i + .5) / NB; R0.push(s * U.lerp(.0215, .0980, u), arc(u) + o.up + rr(-.0062, .0055) * o.size, .14 - .05 * u); }
    const pr = face.project(f3(R0), { it: 8, h: .004, ao: 0 }); for (let k = 0; k < NB * 2; k++) { const s = k < NB ? 1 : -1, u = ((k % NB) + .5) / NB, root = [pr.pos[k * 3], pr.pos[k * 3 + 1], pr.pos[k * 3 + 2]], n = [pr.nor[k * 4], pr.nor[k * 4 + 1], pr.nor[k * 4 + 2]], an = U.lerp(60, -16, Math.pow(u, .85)) + rr(-17, 17), Ln = U.lerp(.026, .037, Math.sin(Math.PI * Math.min(u + .18, 1))) * U.lerp(1, .80, U.ss(.7, 1, u)) * rr(.75, 1.2) * U.lerp(.5, 1, o.size), Rb = rr(.0068, .0096) * U.lerp(.45, 1, o.size); let d = [s * Math.cos(an * D), Math.sin(an * D), 0]; d = U.norm(U.mad(d, n, -U.dot(d, n))); const p = []; for (let q = 0; q < 8; q++) { const t = q / 7; p.push(U.add(U.mad(U.mad(root, d, Ln * t), n, .0015 + .0150 * o.size * Math.sin(Math.PI * .62 * t)), [s * .006 * t * t, -.0050 * t * t, 0])); } L.push({ kind: 'brow', p, n, r: [.50, .92, 1.08, 1.05, .95, .78, .50, .16].map(v => v * Rb), flat: .85, cnt: 150, cov: .1, shade: .95 }); }
    return L;
  };
  /* K.hairLocks(face, { len: .06 cropped, .20 bob, .40 long, part: -1..1 side of the parting, vol: 0..1 fullness, curl: 0..1, fringe: true, under: only what shows below a hat }) */
  K.hairLocks = function (face, o) {
    o = Object.assign({ len: .16, part: .3, vol: .5, curl: .3, fringe: true, under: false, n: 230, seed: 21 }, o || {}); const rnd = U.rng(o.seed * 577), rr = (a, b) => a + (b - a) * rnd(), c = [0, .052, -.012], Rd = [.150, .168, .148], L = [], S = [], R0 = [], crown = [.055 * o.part, .205, -.045];
    const line = ph => U.lerp(U.lerp(.128, .070, U.ss(.5, 1.15, ph)), U.lerp(.02, -.085, U.ss(1.7, 2.7, ph)), U.ss(1.1, 1.7, ph)); // hairline height against the angle from the front
    for (let i = 0; i < o.n * 2.2; i++) { const y = 1 - 1.75 * (i + .5) / (o.n * 2.2), a = i * 2.39996, r = Math.sqrt(1 - y * y), d = [Math.cos(a) * r, y, Math.sin(a) * r], p = [0, 1, 2].map(k => c[k] + d[k] * Rd[k]), ph = Math.atan2(Math.abs(p[0]), p[2]); if (p[1] < line(ph) + .002 || (o.under && (p[1] > .115 || ph < 1.15))) continue; S.push({ ph, y }); R0.push(...p); }
    if (!S.length) return L; const pr = face.project(f3(R0), { it: 8, h: .004, ao: 0 });
    S.forEach((s, i) => {
      const root = [pr.pos[i * 3], pr.pos[i * 3 + 1], pr.pos[i * 3 + 2]], n = [pr.nor[i * 4], pr.nor[i * 4 + 1], pr.nor[i * 4 + 2]], sd = root[0] < 0 ? -1 : 1, front = U.ss(1.0, .3, s.ph), len = o.len * rr(.82, 1.12) * U.lerp(1, .55, front * (o.fringe ? 1 : 0)), st = len / 7, hgt = (.010 + .030 * o.vol) * rr(.7, 1.15), wv = rr(.004, .010) * o.curl * 1.6 * (rnd() < .5 ? -1 : 1), wp = rnd(), wf = rr(.8, 1.3) * U.lerp(.8, 1.6, o.curl) * Math.max(len / .2, .6), p = [U.mad(root, n, -.004)]; let q = U.mad(root, n, .004), dir = U.norm(U.sub(root, crown));
      if (front > .3 && o.fringe) dir = U.norm(U.add(U.mul(dir, .5), [(root[0] > crown[0] ? 1 : -1) * 1.1, -.1, .25])); const lat = U.norm(U.cross(n, [0, 1, .01]));
      for (let k = 1; k < 8; k++) { const t = k / 7; dir = U.norm(U.add(dir, U.mul([0, -1, 0], .16 + .42 * U.clamp(len / .3, .3, 1)))); q = U.mad(q, dir, st); let e = [0, 1, 2].map(j => (q[j] - c[j]) / (Rd[j] + hgt * U.ss(0, .35, t))); if (q[1] < c[1] - .04) e[1] *= U.ss(-.42, -.02, q[1] - c[1]) * .9; const l = U.len(e); if (l < 1) { const m = 1 / Math.max(l, .2); q = [c[0] + (q[0] - c[0]) * m, q[1] > c[1] - .04 ? c[1] + (q[1] - c[1]) * m : q[1], c[2] + (q[2] - c[2]) * m]; }
        if (q[2] > .03 && q[1] < .085 && Math.abs(q[0]) < .135) { const m = U.ss(.085, .03, q[1]); q = [U.lerp(q[0], (q[0] < 0 ? -1 : 1) * .142, m), q[1], U.lerp(q[2], Math.min(q[2], .085), m)]; } // never over the eyes
        const w = TAU * (t * wf + wp); p.push(U.add(U.mad(q, lat, wv * (Math.sin(w) - Math.sin(TAU * wp)) * U.ss(0, .5, t)), U.mul(n, wv * .8 * (Math.cos(w) - Math.cos(TAU * wp)) * U.ss(0, .5, t)))); }
      const Rh = rr(.0135, .0190) * U.lerp(.8, 1.1, o.vol); L.push({ kind: 'hair', p, n: U.norm([n[0], n[1] * .5 + .05, n[2]]), r: [.7, .95, 1.05, 1.05, 1, .86, .6, .22].map(v => v * Rh), flat: .62, cnt: 330, cov: .30 });
    });
    return L;
  };
  /* K.groom(face, locks, { color, size: rig size, frame: P => head joint frame, chest: P => chest frame, loose: P => [offset1, offset2] }) : hangs any mix of the lists above on the face; long hair and beards swing */
  K.groom = function (face, name, locks, o) {
    const k = o.size || 1, loose = y => U.ss(-.12, -.42, y); if (k !== 1) for (const l of locks) { if (l.p.length !== 8) l.p = K.curve8(l.p); l.r = (Array.isArray(l.r) ? l.r : PROF.map(v => v * l.r)).map(v => v * k); }
    const it = K.locks(name, locks, Object.assign({ width: .00054 }, o, { frame: P => big(face.frame(o.frame(P), k), k), bend: (w, u, l, P, q) => {
      if (l.kind === 'lip' || l.kind === 'brow') return U.pt(big(face.frame(o.frame(P), k), k), face.shift(q, face.act || {})); const b = o.loose ? o.loose(P) : [[0, 0, 0], [0, 0, 0]]; if (l.kind === 'hair') { const t = u * u * U.clamp(-(q[1] - .05) / .2, 0, 1.3); return U.mad(w, b[0], t * .8); }
      const g = loose(q[1]) * U.ss(0, .5, u); if (g > 0) { const ch = o.chest && o.chest(P), w2 = ch ? U.pt(big(ch, k), U.add(q, U.sub(U.add([0, 1.20, .025], HC), [0, .90, -.01]))) : w; w = U.lerp3(w, w2, .45 * g * g); w = U.add(w, U.add(U.mul(b[0], g * (1 - g * .5)), U.mul(b[1], g * g))); } return w;
    } }));
    const B = locks.env ? locks : locks.beard; if (B) { // the mass behind a beard, so no skin shows through and its shadow is full
      const gr = U.grid(56, 30), nv = gr.uv.length / 2, ps = f3(nv * 3), kk = f3(nv), env = B.env; for (let i = 0; i < nv; i++) { const ph = (gr.uv[i * 2] * 2 - 1) * 99, a = Math.abs(ph), v = gr.uv[i * 2 + 1], y = U.lerp(B.yTop(a) - .008, Math.min(B.yBot(a) + .030, B.yTop(a) - .012), v), p = env(ph, y, .020 + .010 * v + .03 * U.ss(.80, 1, v)); ps.set(p, i * 3); kk[i] = loose(y); }
      const top = f3(57 * 3); for (let i = 0; i < 57; i++) top.set(ps.subarray(i * 3, i * 3 + 3), i * 3); const pt = face.project(top, { it: 8, h: .004, ao: 0 }); for (let j = 0; j < 5; j++) for (let i = 0; i < 57; i++) { const m = U.ss(0, 4, j), q = (j * 57 + i) * 3; for (let c = 0; c < 3; c++) ps[q + c] = U.lerp(pt.pos[i * 3 + c] - pt.nor[i * 4 + c] * .002, ps[q + c], m); }
      const core = F.item({ name: name + ':core', vis: o.vis, geo: G.geo({ attrs: { aPos: [ps, 3], aI0: [kk, 1] }, index: gr.ix }), U: { M: U.m4(U.I()), M2: U.m4(U.I()), b1: [0, 0, 0], b2: [0, 0, 0], cA: U.mul(o.color, .82) }, bs: it.bs,
        vs: `#include <vert>\nin vec3 aPos;in vec4 aI0;uniform mat4 M,M2;uniform vec3 b1,b2;out vec3 vP;void main(){float k=aI0.x;vec3 p=mix((M*vec4(aPos,1.)).xyz,(M2*vec4(aPos,1.)).xyz,.45*k*k)+b1*k*(1.-k*.5)+b2*k*k;vP=p;gl_Position=uVP*vec4(p,1.);}`,
        fs: `#include <hairFrag>\nin vec3 vP;uniform vec3 cA;out vec4 o;void main(){vec3 N=normalize(cross(dFdx(vP),dFdy(vP)));vec3 V=normalize(uEye.xyz-vP);if(dot(N,V)<0.)N=-N;float s=n3(vP*vec3(160.,18.,160.)).x;o=vec4(hairShade(cA,vP,vec3(0,-1,0),N,V,.4,.42+.16*s,60.,.0),1.);}` });
      K.update(P => { const Hf = big(face.frame(o.frame(P), k), k), ch = o.chest && o.chest(P), b = o.loose ? o.loose(P) : [[0, 0, 0], [0, 0, 0]]; core.U.M = U.m4(Hf); core.U.M2 = ch ? U.m4(U.compose(big(ch, k), U.at([0, .418, .047], U.I()))) : core.U.M; core.U.b1 = b[0]; core.U.b2 = b[1]; });
    }
    return it;
  };

  // ---------------------------------------------------------------- a soft tube that follows any ring or line: fur trims, scarves, rolled hems
  /* K.trim(name, { at: (P, u 0..1, S) => ({ c: centre, n: outward, b: across, s: sway }), closed, rN: half thickness, rB: half width, fur: length or 0, per: length of the line, n: strands, color, mat }) */
  K.trim = function (name, o) {
    o = Object.assign({ closed: true, rN: .017, rB: .032, fur: .031, per: .7, ang: o.closed === false ? 105 : 165, color: [.83, .80, .755], width: .00058, seed: 3, wild: 1 }, o); const M = 96, dat = f3(M * 16), tex = G.tex(M, 4, { f: 'rgba32f', linear: false }), rnd = U.rng(o.seed * 4001 + 7), cl = o.closed ? '1.' : '0.'; let ball = [0, 0, 0, 1];
    const RV = `uniform sampler2D tR;
vec4 rf(int row,float s){float x=s*(${cl}>.5?${M}.:${M - 1}.);int i=int(floor(x));float f=x-float(i);int a,b;if(${cl}>.5){a=((i%${M})+${M})%${M};b=(a+1)%${M};}else{a=clamp(i,0,${M - 1});b=min(a+1,${M - 1});}return mix(texelFetch(tR,ivec2(a,row),0),texelFetch(tR,ivec2(b,row),0),f);}
void ringAt(float s,float a,float g,out vec3 P,out vec3 N,out vec3 B,out vec3 S){vec4 c=rf(0,s),n=rf(1,s),b=rf(2,s);S=rf(3,s).xyz;vec3 nn=normalize(n.xyz),bb=normalize(b.xyz-nn*dot(nn,b.xyz));B=bb;float x=cos(a),y=sin(a);P=c.xyz+nn*x*(c.w+g)+bb*y*(n.w+g);N=normalize(nn*x/(c.w+g)+bb*y/(n.w+g));}
`;
    if (o.fur) {
      const n = Math.round(o.n || U.clamp(o.per * 48000, 8000, 110000)), arc = 2 * (o.rN + o.rB) * (o.ang / 180) * 1.55, cs = .0098, nu = Math.max(4, Math.round(o.per / cs)), nv = Math.max(3, Math.round(arc / cs)), cen = [], a0 = f3(n * 4), a1 = f3(n * 4); for (let i = 0; i < nu; i++) { cen.push([]); for (let j = 0; j < nv; j++) cen[i].push([(i + .15 + .7 * rnd()) / nu, (j + .15 + .7 * rnd()) / nv]); } const A = v => (v * 2 - 1) * o.ang * D;
      for (let k = 0; k < n; k++) { const s = rnd(), a = rnd(), ci = Math.floor(s * nu), cj = Math.floor(a * nv); let best = [s, a], bd = 9; for (let di = -1; di <= 1; di++) for (let dj = -1; dj <= 1; dj++) { let i = ci + di, w = 0; const j = cj + dj; if (j < 0 || j >= nv) continue; if (i < 0 || i >= nu) { if (!o.closed) continue; w = i < 0 ? -1 : 1; i = (i + nu) % nu; } const c = cen[i][j], dx = (c[0] + w - s) * nu, dy = (c[1] - a) * nv, d = dx * dx + dy * dy; if (d < bd) { bd = d; best = [c[0] + w, c[1]]; } } a0.set([0, s, A(a), rnd()], k * 4); a1.set([o.fur * (.62 + .42 * Math.pow(rnd(), .8)), best[0], A(best[1]), rnd()], k * 4); }
      const lc = {}, it = F.item({ name: name + ':fur', cast: '', vis: o.vis, geo: G.geo({ attrs: { aI0: [a0, 4, 1], aI1: [a1, 4, 1] }, count: 16, inst: n, mode: G.gl.TRIANGLE_STRIP }), U: { tR: tex, lod: 1, tA: o.color }, bs: () => ball,
        vs: `#include <vert>
${RV}
in vec4 aI0,aI1;uniform float lod;out vec3 vP,vT,vN;out vec4 vS;
vec3 hp(float s,float a,float L,float t,float seed,out vec3 N){vec3 P,B,S;ringAt(s,a,0.,P,N,B,S);vec3 q=vec3(s*${num(o.per * 15)},a*1.7,5.3);vec3 w=n3l(q,0.).xyz*.85+n3l(q*2.7+3.,0.).yzx*.60;vec3 d=normalize(N+w*${num(.8 * o.wild)}-vec3(0.,.22,0.));vec3 c=n3l(vec3(q.xy*3.1+seed*2.7,t*2.6+seed*5.),0.).xyz;vec3 p=P+d*L*t+c*L*.42*t*t+w.zxy*L*.42*t*t;p.y-=L*.34*t*t;return p+S*t*t;}
void main(){int id=gl_VertexID;float sd=float(id&1)*2.-1.,t=float(id>>1)/7.;vec3 N,Nc,d_;{vec3 a_,b_,c_;ringAt(aI0.y,aI0.z,0.,a_,N,b_,c_);if(dot(N,toEye(a_))<-.5){vP=vT=vN=vec3(0.,1.,0.);vS=vec4(0.);gl_Position=vec4(0.,0.,-9.,1.);return;}}
float L=aI1.x,q=aI0.w,cK=.30+.36*fract(aI1.w*7.13),t2=max(t-.14,0.),t3=min(t+.14,1.);vec3 j=h13(aI0.w*917.+aI0.y*31.)-.5;vec3 P=mix(hp(aI0.y,aI0.z,L,t,q,N),hp(aI1.y,aI1.z,L*1.03,t,0.,Nc),cK*smoothstep(.10,1.,t))+j*L*.34*t*t;
vec3 pa=mix(hp(aI0.y,aI0.z,L,t2,q,d_),hp(aI1.y,aI1.z,L*1.03,t2,0.,d_),cK*smoothstep(.10,1.,t2)),pb=mix(hp(aI0.y,aI0.z,L,t3,q,d_),hp(aI1.y,aI1.z,L*1.03,t3,0.,d_),cK*smoothstep(.10,1.,t3));vec3 T=normalize(pb-pa+j*L*.34*(t3*t3-t2*t2));
P=ribbon(P,T,${num(o.width)}*(1.-.72*t*t)*lod,sd);vP=P;vT=T;vN=normalize(mix(N,Nc,.4));vS=vec4(t,aI0.w,aI1.w,0.);gl_Position=uVP*vec4(P,1.);}`,
        fs: `#include <hairFrag>
in vec3 vP,vT,vN;in vec4 vS;uniform vec3 tA;out vec4 o;void main(){vec3 V=normalize(uEye.xyz-vP),T=normalize(vT),N=normalize(vN);vec3 a=tA*(.93+.13*vS.y);a=mix(a*vec3(.90,.86,.80),a,smoothstep(0.,.6,vS.x));moonK=mix(1.,.14,smoothstep(.26,.66,dot(N,V)));if(dot(N,V)<0.)N=normalize(N-V*dot(N,V)*1.1);o=vec4(hairShade(a,vP,T,N,V,.36,mix(.42,1.,smoothstep(0.,.75,vS.x)),24.,.75),1.);}` });
      it.inst = sh => { const k = (K.orbit ? 'o' : '') + sh, l = lc[k] || (lc[k] = K.lod(sh, ball, o.width)); it.U.lod = l[1]; return Math.floor(n * l[0]); };
    }
    const g = U.grid(192, 22); F.item({ name, vis: o.vis, geo: G.geo({ attrs: { aUV: [g.uv, 2] }, index: g.ix }), U: Object.assign({ tR: tex }, o.uniforms || {}), bs: () => ball,
      vs: `#include <vert>
${RV}
in vec2 aUV;out vec3 vP,vN,vO,vNo,vT;out mat3 vR;out vec4 vX;out vec2 vUV;out float vA;
void main(){vec3 P,N,B,S,Q,d_;float g=0.;
#ifdef SHADOW
g=${num(o.fur * .5)};
#endif
float a=(aUV.y*2.-1.)*${o.closed ? 'PI' : '1.92'};float f=0.;
#ifndef SHADOW
f=${o.fur ? '0.' : num(o.folds === undefined ? .004 : o.folds)}*(n3l(vec3(aUV.x*${num(o.per * 9)},a*1.5,2.),0.).x+.6*n3l(vec3(aUV.x*${num(o.per * 24)},a*2.5,5.),0.).y);
#endif
ringAt(aUV.x,a,g+f,P,N,B,S);ringAt(aUV.x+.004,a,g+f,Q,d_,B,S);vP=P;vN=N;vT=Q-P+1e-6;vO=vec3(aUV.x*${num(o.per)},a*${num((o.rN + o.rB) / 2)},0.);vNo=vec3(0,0,1);vR=mat3(normalize(vT),normalize(cross(N,vT)),N);vX=vec4(aUV.x,a,f,0.);vUV=vO.xy;vA=${o.fur ? '.5' : '1.'};gl_Position=uVP*vec4(P,1.);}`,
      fs: o.fur ? `#include <hairFrag>
in vec3 vP,vN;in vec4 vX;out vec4 o;void main(){vec3 N=normalize(vN),V=normalize(uEye.xyz-vP);moonK=mix(1.,.14,smoothstep(.26,.66,dot(N,V)));if(dot(N,V)<0.)N=-N;float k=n3(vec3(vX.x*300.,vX.y*9.,1.)).x;o=vec4(hairShade(${v3(U.mul(o.color, .79))}*(1.+.25*k),vP,normalize(cross(N,vec3(.3,.8,.1))),N,V,.5,.50,24.,0.),1.);}` : K.matFrag({ mat: o.mat || 'felt(m,N,s,vec3(.3));', glsl: o.glsl, uniforms: o.uniforms }) });
    K.update((P, S) => { const a = [1e9, 1e9, 1e9], b = [-1e9, -1e9, -1e9]; for (let i = 0; i < M; i++) { const q = o.at(P, o.closed ? i / M : i / (M - 1), S), s = q.s || [0, 0, 0]; dat.set([...q.c, o.rN, ...q.n, o.rB, ...q.b, 0, ...s, 0].slice(0, 4), i * 4); dat.set([...q.n, o.rB], (M + i) * 4); dat.set([...q.b, 0], (2 * M + i) * 4); dat.set([...s, 0], (3 * M + i) * 4); for (let c = 0; c < 3; c++) { a[c] = Math.min(a[c], q.c[c]); b[c] = Math.max(b[c], q.c[c]); } } G.upd(tex, dat); ball = [...U.lerp3(a, b, .5), U.len(U.sub(b, a)) / 2 + o.rN + o.rB + (o.fur || 0)]; });
  };
  // a cloth or flesh tube through 7 points that tapers: floppy hats, tails, trunks, tentacles, sleeves of any kind. K.sock(name, { mat, folds }).set([[x,y,z,radius] x 7], hint)
  K.sock = function (name, o) {
    o = Object.assign({ folds: 1 }, o || {}); const g = U.grid(112, 170), hp = f3(28); let ball = [0, 0, 0, 1];
    const it = F.item({ name, vis: o.vis, cast: o.cast === undefined ? 'mld' : o.cast, geo: G.geo({ attrs: { aUV: [g.uv, 2] }, index: g.ix }), U: Object.assign({ hp, hz: [0, 0, 1] }, o.uniforms || {}), bs: () => ball,
      vs: `#include <vert>
in vec2 aUV;uniform vec4 hp[7];uniform vec3 hz;out vec3 vP,vN,vO,vNo,vT;out mat3 vR;out vec4 vX;out vec2 vUV;out float vA;
vec4 cr(float u){float s=clamp(u,0.,1.)*6.;int i=min(int(s),5);float f=s-float(i);vec4 b=hp[i],c=hp[i+1],a=i>0?hp[i-1]:2.*b-c,d=i<5?hp[i+2]:2.*c-b;return .5*(2.*b+(c-a)*f+(2.*a-5.*b+4.*c-d)*f*f+(3.*b-a-3.*c+d)*f*f*f);}
vec3 sock(float u,float th,out float f){vec4 c=cr(u);vec3 T=normalize(cr(u+.012).xyz-cr(u-.012).xyz);vec3 e1=normalize(cross(hz,T)),e2=cross(T,e1);vec3 t0=normalize(cr(max(u-.09,0.)).xyz-cr(max(u-.13,0.)).xyz+1e-5),t1=normalize(cr(min(u+.13,1.)).xyz-cr(min(u+.09,1.)).xyz+1e-5);
  float bend=length(t1-t0);vec3 dir=e1*cos(th)+e2*sin(th);vec3 cv=t1-t0;float inn=dot(dir,cv)/max(length(cv),1e-3);vec3 q=vec3(cos(th),sin(th),u*4.);float a=n3l(q*1.2+2.,0.).x,b=n3l(q*vec3(2.,2.,1.6)+9.,0.).y;float r=max(c.w,0.);
  f=.0060*a+.0070*min(bend,1.2)*sat(.35+.65*inn)*(pow(.5+.5*sin(u*56.+a*2.6+b*1.4+th*.6),1.35)-.45)*smoothstep(.12,.25,u)*min(r/.06,1.);f+=.0065*smoothstep(.02,.14,u)*smoothstep(.62,.25,u)*(pow(.5+.5*sin(th*3.+u*17.+b*2.5),1.4)-.4);f*=min(r/.05,1.)*${num(o.folds)};return c.xyz+dir*(r+f);}
void main(){float th=(aUV.x*2.-1.)*PI,u=aUV.y,f,g;vec3 p=sock(u,th,f);
#ifdef SHADOW
gl_Position=uVP*vec4(p,1.);return;
#endif
vec3 a=sock(u,th+.03,g)-sock(u,th-.03,g),b=sock(min(u+.006,1.),th,g)-sock(max(u-.006,0.),th,g);vec3 n=normalize(cross(a,b)+1e-9);if(dot(n,p-cr(u).xyz)<0.)n=-n;float L=0.;for(int i=0;i<6;i++)L+=length(hp[i+1].xyz-hp[i].xyz);
vP=p;vN=n;vT=normalize(a+1e-7);vO=vec3(th*max(hp[1].w,.02),u*L,.37);vNo=vec3(0,0,1);vR=mat3(vT,normalize(cross(n,vT)),n);vX=vec4(th,u,f,0.);vUV=vO.xy;vA=mix(.45,1.,smoothstep(-.012,.003,f));gl_Position=uVP*vec4(p,1.);}`, fs: K.matFrag(o) });
    it.set = (P, hint) => { P.forEach((q, i) => hp.set(q, i * 4)); if (hint) it.U.hz = hint; const a = P[0], b = P[6]; let r = 0; const c = U.lerp3(a, b, .5); P.forEach(q => { r = Math.max(r, U.len(U.sub(q, c)) + q[3]); }); ball = [...c, r + .03]; return it; }; return it;
  };

  // ---------------------------------------------------------------- coat, robe, dress, jacket: a torso with folds and a simulated skirt
  const SL = { x: [[.64, .262], [.714, .248], [.79, .242], [.86, .250], [.94, .258], [1.01, .250], [1.055, .224], [1.095, .174], [1.13, .126], [1.17, .104]], f: [[.64, .215], [.714, .200], [.79, .200], [.86, .208], [.94, .212], [1.01, .200], [1.055, .178], [1.095, .145], [1.13, .116], [1.17, .098]], b: [[.64, .220], [.714, .196], [.79, .195], [.86, .210], [.94, .216], [1.01, .206], [1.055, .186], [1.095, .145], [1.13, .108], [1.17, .092]] };
  const FA = { x: [[.64, .316], [.714, .321], [.79, .349], [.86, .334], [.94, .306], [1.01, .280], [1.055, .246], [1.095, .186], [1.13, .132], [1.17, .108]], f: [[.64, .324], [.714, .331], [.79, .364], [.86, .341], [.94, .292], [1.01, .244], [1.055, .206], [1.095, .160], [1.13, .122], [1.17, .100]], b: [[.64, .256], [.714, .259], [.79, .280], [.86, .272], [.94, .250], [1.01, .226], [1.055, .200], [1.095, .152], [1.13, .110], [1.17, .092]] };
  /* K.coat({ belly: 0 slim .. 1 very round, wide: 1, len: skirt length in metres (0 none, .28 to the thigh, .50 to the ankle), flare, belt: [r,g,b] or null, mat: material GLSL (s.uv in metres; x.w = 1 on the skirt), size })
     .set(P, { bly }) ; .at(angle, y) = point on the cloth ; .hem(u) ring at the bottom of the skirt */
  K.coat = function (o) {
    o = Object.assign({ name: 'coat', belly: .25, wide: 1, len: .28, flare: 1, belt: null, mat: 'wool(m,N,s,vec3(.12,.10,.09));', size: 1 }, o || {}); const k = o.size, Y = { o }, crv = n => U.curve(SL[n].map((q, i) => [q[0], U.lerp(q[1], FA[n][i][1], o.belly)])), rx0 = crv('x'), zf = crv('f'), zb = crv('b'), rx = y => rx0(y) * U.lerp(o.wide, 1, U.ss(1.05, 1.14, y)), beltY = th => .688 - .010 * Math.cos(th);
    Y.torso = (th, y) => { const s = Math.sin(th), c = Math.cos(th), pw = (v, e) => Math.sign(v) * Math.pow(Math.abs(v), e), w = U.ss(-.5, .5, c); return [rx(y) * pw(s, .92), y, U.lerp(zb(y), zf(y), w) * pw(c, .94)]; };
    Y.torsoN = (th, y) => { const e = .004, n = U.norm(U.cross(U.sub(Y.torso(th, y + e), Y.torso(th, y - e)), U.sub(Y.torso(th + e, y), Y.torso(th - e, y)))), p = Y.torso(th, y); return n[0] * p[0] + n[2] * p[2] < 0 ? U.mul(n, -1) : n; };
    const RP = [0, .56, 0], RW = [0, .70, -.01], RC = [0, .90, -.01], toRest = (f, r) => U.compose(f, U.at(U.mul(r, -1), U.I())); let Mp = U.I(), Mb = Mp, Mc = Mp, bl = [0, 0, 0];
    Y.def = p => { const a = 1 - U.ss(.66, .82, p[1]), c = U.ss(.80, 1.0, p[1]), b = Math.max(1 - a - c, 0), g = Math.exp(-(p[0] ** 2 + (p[1] - .78) ** 2 + (p[2] - .22) ** 2) / .06), P1 = U.pt(Mp, p), P2 = U.pt(Mb, p), P3 = U.pt(Mc, p); return [0, 1, 2].map(i => (P1[i] * a + P2[i] * b + P3[i] * c + bl[i] * g) * k); };
    Y.at = (th, y, out) => Y.def(U.mad(Y.torso(th, y), Y.torsoN(th, y), out || 0));
    Y.frame = (th, y, out) => { const p = Y.at(th, y, out), n = U.norm(U.sub(Y.at(th, y, (out || 0) + .05), p)), u = U.sub(Y.at(th, y + .02, out), p), x = U.norm(U.cross(u, n)); return U.frame(p, x, U.cross(n, x), n); }; // for buttons, badges, buckles: z points out of the cloth
    const nu = 200, nvv = 110, g = U.grid(nu, nvv), n = g.uv.length / 2, ps = f3(n * 3), nr = f3(n * 4), ex = f3(n * 4), arm = [.90, 1.10]; for (let i = 0; i < n; i++) { const th = (g.uv[i * 2] * 2 - 1) * Math.PI, y = U.lerp(.655, 1.165, g.uv[i * 2 + 1]); ps.set(Y.torso(th, y), i * 3); nr.set([...Y.torsoN(th, y), 1], i * 4); ex.set([th, y, th * .3, 0], i * 4); }
    const belt = o.belt ? `x.z>.5` : 'false', matS = `if(${belt}){leather(m,N,s,${v3(o.belt || [.03, .02, .015])},.25,.5);}else{${o.mat}}`;
    const tU = Object.assign({ mP: U.m4(Mp), mB: U.m4(Mp), mC: U.m4(Mp), bly: [0, 0, 0], mv: [0, 0, 0, 0], sk: k }, o.uniforms || {}); let ball = [0, 0, 0, 1];
    Y.torsoItem = F.item({ name: o.name, vis: o.vis, geo: G.geo({ attrs: { aPos: [ps, 3], aNor: [nr, 4], aExt: [ex, 4] }, index: g.ix }), U: tU, bs: () => ball,
      vs: `#include <vert>
uniform mat4 mP,mB,mC;uniform vec3 bly;uniform vec4 mv;uniform float sk;in vec3 aPos;in vec4 aNor;in vec4 aExt;out vec3 vP,vN,vO,vNo,vT;out mat3 vR;out vec4 vX;out vec2 vUV;out float vA;
vec3 tdef(vec3 p,vec3 q,out mat3 R){float a=1.-smoothstep(.66,.82,q.y),c=smoothstep(.80,1.,q.y),b=max(1.-a-c,0.);vec3 d=q-vec3(0.,.78,.22);float g=exp(-dot(d,d)/.06);mat4 M=mP*a+mB*b+mC*c;R=mat3(M);return ((M*vec4(p,1.)).xyz+bly*g)*sk;}
float fold(float th,float y){float s=sin(th),c=cos(th);vec3 q=vec3(s,y*3.,c);float a=n3l(q*1.6+3.,0.).x,b=n3l(q*vec3(3.2,1.3,3.2)+7.,0.).y,h=.0045*a;h+=.0095*exp(-max(y-.735,0.)/.055)*(pow(.5+.5*sin(th*19.+b*3.2+a*2.),1.3)-.45)*(.6+.4*b);
  float side=s*mv.y,cp=sat(side*4.5+.16),ph=y*62.+b*2.2+th*1.2*sign(s);h+=.0100*cp*smoothstep(.72,.79,y)*smoothstep(.99,.88,y)*s*s*(pow(.5+.5*sin(ph),1.5)-.4);float dg=th*6.5-y*24.*sign(mv.x+.0001)+a*1.6;h+=.0065*min(abs(mv.x)*3.2,1.)*smoothstep(.72,.80,y)*smoothstep(1.04,.93,y)*(pow(.5+.5*sin(dg),1.4)-.42);
  float ar=abs(abs(th)-1.22);h+=.0075*g1(ar,.42)*smoothstep(.90,.99,y)*smoothstep(1.10,1.03,y)*(pow(.5+.5*sin(ar*17.-y*40.+a*1.5),1.3)-.4);return h*smoothstep(.708,.742,y)*${num(o.folds === undefined ? 1 : o.folds)};}
void main(){float th=aExt.x,y=aExt.y,by=y-(.692-.010*cos(th)),bk=${o.belt ? 'smoothstep(.030,.026,abs(by))' : '0.'};vec3 n=aNor.xyz;float f=fold(th,y)+.009*bk,e=.006;mat3 R;
#ifdef SHADOW
gl_Position=uVP*vec4(tdef(aPos+n*f,aPos,R),1.);return;
#endif
vec3 t=normalize(cross(vec3(0,1,0),n)),b=cross(n,t);float r=length(aPos.xz),ft=fold(th+e/max(r,.1),y)+.009*bk,fb=fold(th,y+e)+.009*bk;vec3 nn=normalize(n-t*(ft-f)/e-b*(fb-f)/e*sqrt(max(1.-n.y*n.y,.05)));vec3 P=tdef(aPos+n*f,aPos,R);
vP=P;vN=R*nn;vT=R*t;vO=aPos;vNo=n;vR=R;vX=vec4(th,y,bk,0.);vUV=aExt.zy;vA=mix(1.,smoothstep(-.012,.004,f-.009*bk),1.-bk)*smoothstep(1.17,1.05,y);gl_Position=uVP*vec4(P,1.);}`, fs: K.matFrag({ mat: matS, glsl: o.glsl, uniforms: o.uniforms }) });
    // ---- the skirt: position-based cloth over the moving legs, baked once per shot
    const NU = 96, NV = 20, id = (i, j) => ((i + NU) % NU) + j * NU, N_ = NU * NV; let tex, dat, span, rest, sim; Y.NU = NU; Y.NV = NV;
    if (o.len) {
      rest = new Float64Array(N_ * 3); const w = new Float64Array(N_), Cc = []; for (let j = 0; j < NV; j++) for (let i = 0; i < NU; i++) { const th = (i / NU * 2 - 1) * Math.PI, t = j / (NV - 1), a = Y.torso(th, .69), Rr = Math.hypot(a[0], a[2]), lk = o.len / .285, fl = .085 * o.flare * Math.pow(lk, .8) * Math.pow(t, 1.2), pipe = Math.pow(t, 1.15) * Math.pow(lk, .5) * (.0195 * Math.cos(th * 11 + .4 + .8 * Math.sin(th * 2)) + .010 * Math.cos(th * 7 + 2.1) + .006 * Math.cos(th * 17 + 4.4)), r = Rr * .985 + fl + pipe, q = id(i, j) * 3; rest[q] = a[0] / Rr * r; rest[q + 1] = beltY(th) - o.len * t * (1 - .04 * Math.cos(th)); rest[q + 2] = a[2] / Rr * r; w[id(i, j)] = j === 0 ? 0 : j >= NV - 3 ? .42 : 1; }
      const link = (a, b, s) => Cc.push(a, b, Math.hypot(rest[a * 3] - rest[b * 3], rest[a * 3 + 1] - rest[b * 3 + 1], rest[a * 3 + 2] - rest[b * 3 + 2]), s); for (let j = 0; j < NV; j++) for (let i = 0; i < NU; i++) { if (j) link(id(i, j), id(i + 1, j), .95); if (j < NV - 1) { link(id(i, j), id(i, j + 1), 1); link(id(i, j), id(i + 1, j + 1), .45); link(id(i + 1, j), id(i, j + 1), .45); } if (j) link(id(i, j), id(i + 2, j), .30); if (j < NV - 2) link(id(i, j), id(i, j + 2), .34); if (j && i % 2 === 0) link(id(i, j), id(i + 4, j), .10); }
      const nc = Cc.length / 4, ca = new Int32Array(nc), cb = new Int32Array(nc), cd = new Float64Array(nc), cs = new Float64Array(nc); for (let i = 0; i < nc; i++) { ca[i] = Cc[i * 4]; cb[i] = Cc[i * 4 + 1]; cd[i] = Cc[i * 4 + 2]; cs[i] = Cc[i * 4 + 3]; }
      span = f3(N_); for (let q = 0; q < N_; q++) { const j = Math.floor(q / NU), i = q % NU, a = id(i - 1, j) * 3, b = id(i + 1, j) * 3; span[q] = Math.hypot(rest[a] - rest[b], rest[a + 1] - rest[b + 1], rest[a + 2] - rest[b + 2]); }
      const bake = sh => {
        const S = K.mv.shots[sh], hz = 240, dt = 1 / hz, a0 = S.a - 1.3, steps = Math.ceil((S.b + .05 - a0) * hz), out = { t0: S.a - .05, f: [] }, p = Float64Array.from(rest), q = Float64Array.from(rest), v = new Float64Array(N_ * 3), caps = new Float64Array(64), z0f = P => (P.rootZ || 0) / k, G9 = 9.81 / k;
        for (let s = 0; s < steps; s++) {
          const t = a0 + s * dt, P = K.mv.pose(t, sh, true), z0 = z0f(P), Q = (o.pick ? o.pick(P) : P), M = toRest(un(Q.pel, k), RP); let nk = 0; const cap = (a, b, r1, r2) => { caps.set([a[0], a[1], a[2] - z0, b[0], b[1], b[2] - z0, r1, r2], nk * 8); nk++; }, sc = v => U.mul(v, 1 / k), fat = U.lerp(.80, 1, o.belly);
          for (const l of Q.legs) { const h = sc(l.hip), kn = sc(l.knee), an = sc(l.ank); cap(h, kn, .118 * fat, .106 * fat); cap(kn, U.lerp3(an, kn, .3), .106 * fat, .100 * fat); } { const c = U.pt(un(Q.pel, k), [0, .03, .02]); cap(U.add(c, [-.09, 0, 0]), U.add(c, [.09, 0, 0]), U.lerp(.160, .215, o.belly), U.lerp(.160, .215, o.belly)); }
          for (let i = 0; i < NU; i++) { const e = i * 3, a = U.pt(M, [rest[e], rest[e + 1], rest[e + 2]]); p[e] = q[e] = a[0]; p[e + 1] = q[e + 1] = a[1]; p[e + 2] = q[e + 2] = a[2] - z0; } if (!s) for (let i = NU; i < N_; i++) { const e = i * 3, a = U.pt(M, [rest[e], rest[e + 1], rest[e + 2]]); p[e] = a[0]; p[e + 1] = a[1]; p[e + 2] = a[2] - z0; }
          const dm = Math.exp(-1.7 * dt); for (let i = NU; i < N_; i++) { const e = i * 3; v[e] *= dm; v[e + 1] = v[e + 1] * dm - G9 * dt; v[e + 2] *= dm; q[e] = p[e] + v[e] * dt; q[e + 1] = p[e + 1] + v[e + 1] * dt; q[e + 2] = p[e + 2] + v[e + 2] * dt; }
          for (let it = 0; it < 8; it++) { for (let c = 0; c < nc; c++) { const a = ca[c], b = cb[c], wa = w[a], wb = w[b], W_ = wa + wb; if (!W_) continue; const A = a * 3, B = b * 3, dx = q[B] - q[A], dy = q[B + 1] - q[A + 1], dz = q[B + 2] - q[A + 2], L = Math.sqrt(dx * dx + dy * dy + dz * dz) || 1e-6, h = cs[c] * (L - cd[c]) / L / W_; q[A] += dx * h * wa; q[A + 1] += dy * h * wa; q[A + 2] += dz * h * wa; q[B] -= dx * h * wb; q[B + 1] -= dy * h * wb; q[B + 2] -= dz * h * wb; }
            if (it % 3 === 1) for (let i = NU; i < N_; i++) { const e = i * 3; for (let c = 0; c < nk; c++) { const u = c * 8, ax = caps[u], ay = caps[u + 1], az = caps[u + 2], bx = caps[u + 3] - ax, by = caps[u + 4] - ay, bz = caps[u + 5] - az, px = q[e] - ax, py = q[e + 1] - ay, pz = q[e + 2] - az, h = U.clamp((px * bx + py * by + pz * bz) / (bx * bx + by * by + bz * bz), 0, 1), dx = px - bx * h, dy = py - by * h, dz = pz - bz * h, d = Math.sqrt(dx * dx + dy * dy + dz * dz), r = caps[u + 6] + (caps[u + 7] - caps[u + 6]) * h + .012; if (d < r && d > 1e-6) { const m = (r - d) / d; q[e] += dx * m; q[e + 1] += dy * m; q[e + 2] += dz * m; } } if (q[e + 1] < .012) q[e + 1] = .012; } }
          for (let i = NU; i < N_; i++) { const e = i * 3; for (let c = 0; c < 3; c++) { v[e + c] = (q[e + c] - p[e + c]) / dt; p[e + c] = q[e + c]; } } if (t >= out.t0 - 1e-9 && s % 4 === 0) { if (!out.f.length) out.t0 = t; out.f.push(f3(p)); }
        } return out;
      }; const bank = {}; sim = sh => bank[sh] || (bank[sh] = bake(sh)); tex = G.tex(NU, NV, { f: 'rgba32f', linear: false }); dat = f3(N_ * 4); const gs = U.grid(384, 70), sl = f3(N_);
      Y.pose = (P, sh, t) => { const B = sim(sh), x = U.clamp((t - B.t0) * 60, 0, B.f.length - 1.001), i = Math.floor(x), f = x - i, a = B.f[i], b = B.f[i + 1] || a, z = P.rootZ || 0; for (let q = 0; q < N_; q++) { dat[q * 4] = (a[q * 3] * (1 - f) + b[q * 3] * f) * k; dat[q * 4 + 1] = (a[q * 3 + 1] * (1 - f) + b[q * 3 + 1] * f) * k; dat[q * 4 + 2] = (a[q * 3 + 2] * (1 - f) + b[q * 3 + 2] * f) * k + z; }
        for (let j = 0; j < NV; j++) for (let i = 0; i < NU; i++) { const a = id(i - 1, j) * 4, b = id(i + 1, j) * 4; sl[id(i, j)] = 1 - Math.hypot(dat[a] - dat[b], dat[a + 1] - dat[b + 1], dat[a + 2] - dat[b + 2]) / (span[id(i, j)] * k); } for (let j = 0; j < NV; j++) for (let i = 0; i < NU; i++) { let s = 0; for (let q = -3; q <= 3; q++) s += sl[id(i + q, j)] * [.20, .17, .13, .10][Math.abs(q)]; dat[id(i, j) * 4 + 3] = Math.min(.0030 + .030 * Math.sqrt(Math.max(s + .010, 0)), .0115) * k; } G.upd(tex, dat); };
      Y.skPt = (i, j) => { const q = id(((i % NU) + NU) % NU, j) * 4; return [dat[q], dat[q + 1], dat[q + 2]]; };
      Y.hem = (u, S) => { const x = u * NU, i = Math.floor(x), f = x - i, m = (a, j) => U.lerp3(Y.skPt(i + a, j), Y.skPt(i + a + 1, j), f), a = m(0, NV - 1), b = m(0, NV - 4), t = U.norm(U.sub(m(1, NV - 1), m(-1, NV - 1))), B = U.norm(U.sub(b, a)), c = ball; let n = U.norm(U.cross(t, B)); if (n[0] * (a[0] - c[0]) + n[2] * (a[2] - c[2]) < 0) n = U.mul(n, -1); return { c: U.mad(U.mad(a, B, .022 * k), n, .006 * k), n, b: B }; };
      const kf = num(o.folds === undefined ? 1 : o.folds);
      Y.skirtItem = F.item({ name: o.name + ':skirt', vis: o.vis, geo: G.geo({ attrs: { aUV: [gs.uv, 2] }, index: gs.ix }), U: Object.assign({ tSk: tex }, o.uniforms || {}), bs: () => ball,
        vs: `#include <vert>
uniform sampler2D tSk;in vec2 aUV;out vec3 vP,vN,vO,vNo,vT;out mat3 vR;out vec4 vX;out vec2 vUV;out float vA;
vec4 bs(float t){float a=1.-t;return vec4(a*a*a,3.*t*t*t-6.*t*t+4.,3.*a*a*a-6.*a*a+4.,t*t*t)/6.;}
vec4 sk4(float u,float v){float x=u*${NU}.,y=clamp(v,0.,1.)*${NV - 1}.;int i=int(floor(x)),j=min(int(floor(y)),${NV - 2});vec4 a=bs(x-float(i)),b=bs(y-float(j));vec4 r=vec4(0.);for(int m=0;m<4;m++){int jj=j+m-1;vec4 s=vec4(0.);for(int k=0;k<4;k++){int ii=(i+k-1+${NU * 4})%${NU};vec4 q;if(jj<0)q=2.*texelFetch(tSk,ivec2(ii,0),0)-texelFetch(tSk,ivec2(ii,1),0);else if(jj>${NV - 1})q=2.*texelFetch(tSk,ivec2(ii,${NV - 1}),0)-texelFetch(tSk,ivec2(ii,${NV - 2}),0);else q=texelFetch(tSk,ivec2(ii,jj),0);s+=q*a[k];}r+=s*b[m];}return r;}
float skF(float th,float v,float w){vec3 q=vec3(sin(th),v*.8,cos(th));float a=n3l(q*1.7+4.,0.).x,b=n3l(q*vec3(3.3,1.5,3.3)+11.,0.).y;float g=.0085*${num(k)}*smoothstep(.085,.18,v)*exp(-v/.30)*(pow(.5+.5*sin(th*25.+b*3.6+a*2.2),1.4)-.42);float s=sin(th*13.+a*3.4+(v-.25)*(2.6*b+2.2*a));return ${kf}*(g+w*smoothstep(.10,.42,v)*(pow(.5+.5*s,1.5)-.40))*smoothstep(1.02,.86,v);}
void main(){float th=(aUV.x*2.-1.)*PI;vec4 p4=sk4(aUV.x,aUV.y);
#ifdef SHADOW
gl_Position=uVP*vec4(p4.xyz+vec3(sin(th),0.,cos(th))*skF(th,aUV.y,p4.w),1.);return;
#endif
float e=.0022;vec3 p=p4.xyz,a=(sk4(aUV.x+e,aUV.y)-sk4(aUV.x-e,aUV.y)).xyz,b=(sk4(aUV.x,aUV.y+.012)-sk4(aUV.x,aUV.y-.012)).xyz;vec3 n=normalize(cross(b,a));if(dot(n,vec3(sin(th),0.,cos(th)))<0.)n=-n;float f=skF(th,aUV.y,p4.w),fu=skF(th+.012,aUV.y,p4.w),fv=skF(th,aUV.y+.02,p4.w);
p+=n*f;n=normalize(n-normalize(a)*(fu-f)/(.012/TAU*length(a)/(2.*e))-normalize(b)*(fv-f)/(.02*length(b)/.024));vP=p;vN=n;vT=normalize(a);vO=vec3(th*.33,-aUV.y*${num(o.len)},.2);vNo=vec3(0,0,1);vR=mat3(vT,normalize(cross(n,vT)),n);vX=vec4(th,aUV.y,0.,1.);vUV=vO.xy;vA=mix(.45,1.,smoothstep(0.,.16,aUV.y))*mix(.55,1.,smoothstep(-.0045,.0022,f));gl_Position=uVP*vec4(p,1.);}`, fs: K.matFrag({ mat: matS.replace(belt, 'false'), glsl: o.glsl, uniforms: o.uniforms }) });
    }
    Y.set = (P, S, a) => { Mp = toRest(un(P.pel, k), RP); Mb = toRest(un(P.bel, k), RW); Mc = toRest(un(P.che, k), RC); bl = U.mul(a && a.bly || [0, 0, 0], o.belly / k); const tw = Math.atan2(P.che.z[0], P.che.z[2]) - Math.atan2(P.pel.z[0], P.pel.z[2]), sb = Math.asin(U.clamp(P.che.x[1], -1, 1)) - Math.asin(U.clamp(P.pel.x[1], -1, 1)); Object.assign(tU, { mP: U.m4(Mp), mB: U.m4(Mb), mC: U.m4(Mc), bly: bl, mv: [tw, sb, 0, 0] }); ball = [...U.lerp3(P.pel.o, P.che.o, .4), (.55 + o.len * .8) * k]; if (o.len) Y.pose(P, S.sh, P.t); };
    return Y;
  };

  // ---------------------------------------------------------------- boots, hands, hats, a lantern
  const soleG = `float soleP(vec2 p){float a=length(p-vec2(0.,-.060))-.0465;float b=length((p-vec2(.004,.146))*vec2(1.,.90))-.0655;float c=length(vec2(p.x-.002,max(abs(p.y-.045)-.09,0.)))-.041;return smin(smin(a,b,.05),c,.045);}\n`;
  /* K.boots({ color, sole, tall: .30 (metres), strap: true, mat }) .set(P.legs, size) */
  K.boots = function (o) {
    o = Object.assign({ name: 'boot', color: [.052, .0245, .0135], sole: [.026, .019, .0145], tall: .30, strap: true, polish: .6, wear: .3, dust: null, dustAmount: .5 }, o || {}); const T = o.tall, ank = [0, .10, 0], ball = [0, .012, .122];
    const its = [1, -1].map(s => K.part(o.name + (s > 0 ? 'L' : 'R'), { box: [[-.096, -.008, -.130], [.096, T + .008, .242]], h: .0016, ao: .03, bones: [ank, ball, ank], weights: 'float ws=smoothstep(.095,.175,p.y)*smoothstep(.12,.05,p.z),wt=smoothstep(.092,.150,p.z+.10*(p.y-.012));w[2]=ws;w[1]=(1.-ws)*wt;w[0]=(1.-ws)*(1.-wt);', glsl: soleG, map: `vec4 map(vec3 p){p.x*=${num(s)};float a=n3l(p*9.+2.,0.).x,b=n3l(p*21.+5.,0.).y;float d=ell(p,vec3(0.,.060,-.050),vec3(.0530,.062,.0590));d=smin(d,cap(p,vec3(0.,.080,-.01),vec3(.002,.058,.105),.0500),.03);d=smin(d,ell(p,vec3(.003,.0520,.148),vec3(.0660,.0500,.0740)),.035);d=smin(d,cone(p,vec3(0.,.118,.004),vec3(0.,.070,.10),.0560,.0440),.03);d=smin(d,cone(p,vec3(0.,.10,-.008),vec3(0.,.310,-.012),.0670,.0840),.045);d+=.0030*a+.0010*b;
  float an=g1(p.y-.128,.042)*smoothstep(-.045,.045,p.z);d+=.0062*an*(pow(.5+.5*sin((p.y-.30*p.z)*150.+a*2.2+p.x*9.),1.6)-.45);float bk=g1(p.y-.135,.035)*smoothstep(.0,-.05,p.z);d+=.0035*bk*(pow(.5+.5*sin(p.y*170.+a*2.),1.6)-.45);float bl=g1(p.z-.098,.026)*smoothstep(.055,.085,p.y);d+=.0036*bl*(pow(.5+.5*sin(p.z*260.+a*1.6+abs(p.x)*14.),1.6)-.45);
  float cz=p.z-(.128-5.2*p.x*p.x+.06*max(p.y-.06,0.));d-=.0022*smoothstep(-.0012,.0012,cz)*step(.0,p.z);float hc=(-.034-p.z)+.5*max(.02-p.y,0.)-max(p.y-.112,0.)*1.6;d-=.0020*smoothstep(-.0012,.0012,hc)*step(p.z,0.);d=smax(d,.0215-p.y,.007);d=smax(d,p.y-${num(T)},.008);float strap=0.,br=0.;
  ${o.strap ? `{vec3 sn=normalize(vec3(0.,.80,.60));float st=dot(p-vec3(0.,.122,.012),sn);float sd=smax(d-.0046,abs(st)-.0125,.0022);strap=step(sd,d);d=min(d,sd);vec3 bp=p-vec3(.0665,.1210,.0135);bp.xy*=r2(.10);bp.yz*=r2(-.64);float bx=box2(bp.yz,vec2(.0165,.0145),.004);float bu=smax(abs(bx+.0026)-.0026,abs(bp.x)-.0042,.0016);br=step(bu,d);d=min(d,bu);}` : ''}
  float q=soleP(p.xz);float w=smax(q-.0068,abs(p.y-.0205)-.0038,.0022);float s1=smax(q-.0040,abs(p.y-.0100)-.0100,.0028);s1=smax(s1,-smax(abs(p.z-.022)-.026,p.y-.0085,.003),.003);s1+=.0032*smoothstep(-.35,.35,sin((p.z+abs(p.x)*.55)*230.))*smoothstep(.0,-.006,q)*smoothstep(.0075,.0035,p.y);float sl=min(w,s1);float so=step(sl,d);d=smin(d,sl,.0016);return vec4(d,so,strap*(1.-br),br);}`,
      mat: `vec3 p=vec3(o.x*${num(s)},o.yz);float cz=p.z-(.128-5.2*p.x*p.x+.06*max(p.y-.06,0.)),hc=(-.034-p.z)-max(p.y-.112,0.)*1.6;if(x.z>.5)metal(m,N,s,vec3(.86,.60,.255),.25,.1);else if(x.x>.5){leather(m,N,s,${v3(o.sole)},.2,.1);m.rough=.66;m.alb=mix(m.alb,${v3(U.mad([.05, .03, .015], o.color, 1.2))},step(.0168,p.y));}
 else{${o.mat || `leather(m,N,s,${v3(o.color)}*(x.y>.5?.65:1.),${num(o.wear)}*(.55*g1(p.z-.205,.035)*smoothstep(.02,.07,p.y)+.35+.6*g1(cz,.0022)+.6*g1(hc,.0022)),${num(o.polish)});if(x.y<.5){float d1=min(abs(cz-.0042),abs(cz-.0074));float st=max(step(0.,p.z)*g1(d1,.0010),step(p.z,0.)*g1(hc-.0045,.0010))*step(.34,fract((p.x+p.y*.8)/.0052))*smoothstep(2.5,.8,s.px*500.);m.alb=mix(m.alb,m.alb*4.+vec3(.12,.08,.04),st*.7);}`}}
 ${o.dust ? `dust(m,N,s,${v3(o.dust)},${num(o.dustAmount)}+.45*smoothstep(.075,.018,p.y));` : ''}` }));
    return { items: its, set: (legs, k) => { k = k || 1; legs.forEach((l, i) => { const f = un(l.foot.frame, k), b = U.compose(f, U.at(U.sub(ball, ank), U.rotX(l.foot.bend || 0))); its[i].at(U.I(), k).pose([f, b, un(l.shin, k)]); }); } };
  };
  /* K.hands({ kind: 'mitten' | 'glove' | 'bare', color, curl: [left, right] 0 open .. 1 round a handle, stripe: [r,g,b], mat, h }) .set(P.arms, size) */
  K.hands = function (o) {
    o = Object.assign({ name: 'hand', kind: 'mitten', color: [.16, .05, .04], curl: [.25, .25], spread: .35, stripe: null }, o || {}); const mit = o.kind === 'mitten', its = [1, -1].map((s, i) => {
      const c = o.curl[i], ck = num(s); let map;
      if (mit) map = `vec4 map(vec3 p){p.x*=${ck};float d=ell(p,vec3(.001,-.052,-.001),vec3(.0300,.060,.0485));d=smin(d,ell(p,vec3(0.,-.128,-.001),vec3(.0225,.066,.0465)),.030);d=smin(d,cone(p,vec3(0.,.045,0.),vec3(0.,-.020,0.),.0400,.0345),.022);${c > .6 ? 'float t=cone(p,vec3(-.006,-.036,.031),vec3(-.036,-.064,.0445),.0195,.0180);t=smin(t,cone(p,vec3(-.036,-.064,.0445),vec3(-.0555,-.0900,.0300),.0180,.0158),.006);' : 'float t=cone(p,vec3(-.003,-.034,.030),vec3(-.0105,-.074,.0570),.0195,.0180);t=smin(t,cone(p,vec3(-.0105,-.074,.0570),vec3(-.0150,-.100,.0615),.0180,.0160),.006);'}float th=step(t,d-.0015);d=smin(d,t,.016);d+=.0022*n3l(p*16.,0.).x;return vec4(d,th,0.,0.);}`;
      else map = `float fing(vec3 p,vec3 b,float fan,float L,float r){vec3 q=p-b;q.yz*=r2(fan);float d=1e3;for(int i=0;i<3;i++){float l=L*(i==0?.44:i==1?.31:.25),a=${num(.10 + 1.25 * c)}*(i==0?.75:1.);q.xy*=r2(-a);d=min(d,cone(q,vec3(0.),vec3(0.,-l,0.),r*(1.-.08*float(i)),r*(.92-.08*float(i))));q.y+=l;}return d;}
vec4 map(vec3 p){p.x*=${ck};float d=rbox(p-vec3(.001,-.048,-.002),vec3(.0065,.036,.030),.0125);d=smin(d,cone(p,vec3(0.,.05,0.),vec3(0.,-.022,0.),.0265,.0235),.026);d=smin(d,ell(p,vec3(-.008,-.048,.022),vec3(.016,.030,.017)),.014);float S=${num(o.spread * (1 - c * .8))},f=fing(p,vec3(0.,-.090,-.030),-.28*S-.02,.058,.0098);f=min(f,fing(p,vec3(.001,-.096,-.0105),-.08*S,.074,.0108));f=min(f,fing(p,vec3(.001,-.097,.0095),.09*S,.078,.0112));f=min(f,fing(p,vec3(0.,-.092,.0285),.26*S+.02,.070,.0108));d=smin(d,f,.009);
 vec3 b=vec3(-.006,-.030,.030);float t=cone(p,b,b+vec3(${num(-.008 - .030 * c)},-.032,${num(.026 - .004 * c)}),.0150,.0128);t=smin(t,cone(p,b+vec3(${num(-.008 - .030 * c)},-.032,${num(.026 - .004 * c)}),b+vec3(${num(-.014 - .060 * c)},${num(-.064)},${num(.036 - .032 * c)}),.0125,.0105),.004);d=smin(d,t,.012);return vec4(d,0.,0.,0.);}`;
      const bend = mit ? (c > .6 ? [-.098, .030] : [-.090, U.lerp(.40, .080, U.clamp(c / .3, 0, 1))]) : null;
      return K.part(o.name + (i ? 'R' : 'L'), { box: [[-.092, -.215, -.072], [.092, .056, .100]], h: o.h || .0014, ao: .03, open: true, map, deform: mit ? `vec3 deform(vec3 q){vec3 p=vec3(q.x*${ck},q.yz);float y0=${num(bend[0])},R=${num(bend[1])};if(p.y<y0&&p.z<.040+(p.y-y0)*-.0){float a=(y0-p.y)/R;p=vec3(-R+(R+p.x)*cos(a),y0-(R+p.x)*sin(a),p.z*(1.-.10*sat(a/3.)));}return vec3(p.x*${ck},p.yz);}` : undefined,
        mat: o.mat || (o.kind === 'bare' ? `skin(m,N,s,${v3(o.color)},.25);` : o.kind === 'glove' ? `leather(m,N,s,${v3(o.color)},.25,.4);` : `vec3 p=vec3(o.x*${ck},o.yz);float n=34.;vec3 pv=vec3(0,-1,0),pu=normalize(cross(pv,s.n)+vec3(1e-4));vec2 uv=vec2(atan(p.z/.046,p.x/.028)/TAU*n,-o.y/.0061);if(x.x>.5)uv.x=atan(p.x+.01,p.z-.05)/TAU*14.;vec3 c=${v3(o.color)};${o.stripe ? `float r=floor(uv.y-abs(fract(uv.x)-.5)*1.56);if(x.x<.5&&(r==3.||r==4.||r==8.||r==12.||r==13.))c=${v3(o.stripe)};` : ''}knit(m,N,s,c,uv,normalize(s.R*pu),normalize(s.R*pv),.0061);`) });
    });
    return { items: its, set: (arms, k) => arms.forEach((a, i) => its[i].at(a.hand, k || 1)) };
  };
  /* K.hat({ kind: 'cap' knitted beanie | 'floppy' long soft cone | 'brim', color, mat, band:[r,g,b], pom:[r,g,b], trim:[r,g,b] fur band, seed }) .set(headJoint, size, swing [3 offsets]) */
  K.hat = function (o) {
    o = Object.assign({ name: 'hat', kind: 'cap', color: [.10, .12, .16] }, o || {}); const k0 = o.size || 1, it = { o }, pomAt = { p: [0, 0, 0], y: [0, 1, 0] };
    const dome = (h, n, mat) => K.part(o.name + n, { box: [[-.19, .10, -.19], [.19, .44, .19]], h: .0024, ao: .04, map: `vec4 map(vec3 p){vec3 c=vec3(0.,.232,-.004);float a=atan(p.x,p.z),d=ell(p,c,vec3(.166,${num(h)},.166));float y0=.226+.034*cos(a);d=smax(d,y0-.030-p.y,.006);float rl=length(vec2((length(p.xz/vec2(1.,1.))-.158)/.017,(p.y-y0-.012)/.046))-1.;rl*=.017;float b=step(rl,d);d=smin(d,rl,.004);d=smax(d,-ell(p,c,vec3(.146,${num(h - .02)},.146)),.003);return vec4(d,b,0.,0.);}`, mat });
    if (o.kind === 'cap') it.cap = dome(.150, '', o.mat || `vec3 c=x.x>.5?${v3(o.band || U.mul(o.color, .8))}:${v3(o.color)};if(x.x>.5){float a=atan(o.x,o.z);float rib=cos(a*62.);knitY(m,N,s,c*mix(.45,1.1,smoothstep(-.9,.6,rib)),vec2(0.,-.004),.16,.0075);N=normalize(N+s.R*vec3(cos(a),0.,-sin(a))*sin(a*62.)*.5);}else knitY(m,N,s,c,vec2(0.,-.004),.16,.0085);`);
    if (o.kind === 'floppy') { const mat = o.mat || `wool(m,N,s,${v3(o.color)});`; it.under = dome(.126, ':under', mat); it.sock = K.sock(o.name, { mat }); it.pts = o.pts || [[0, .262, -.004, .149], [-.004, .316, -.010, .135], [-.032, .369, -.012, .108], [-.086, .395, -.004, .081], [-.146, .372, .010, .064], [-.190, .306, .024, .046], [-.212, .232, .032, .024]]; }
    if (o.kind === 'brim') it.brim = K.part(o.name, { box: [[-.33, .10, -.33], [.33, .46, .33]], h: .0034, ao: .06, map: `vec4 map(vec3 p){vec3 q=p;float r=length(p.xz),a=atan(p.x,p.z);float y0=.236+.030*cos(a)*smoothstep(.1,.2,r)+.016*sin(a*2.+.6)*smoothstep(.17,.30,r)-.10*max(r-.16,0.)*${num(o.droop === undefined ? 1 : o.droop)};float b=smax(abs(p.y-y0)-.0048,r-${num(o.width || .285)},.004);b=smax(b,.140-r,.004);float h=${num(o.high || .150)};float c=smax(length(p.xz/vec2(1.,1.04))-mix(.162,.130,smoothstep(.23,.23+h,p.y)),abs(p.y-.236-h*.5)-h*.5,.045);c+=.012*exp(-p.x*p.x/.0016)*smoothstep(.10,.0,.236+h-p.y);float d=smin(b,c,.016);d+=.0025*n3l(p*9.,0.).x;float bd=smoothstep(.030,.027,abs(p.y-y0-.022))*step(r,.19)*step(y0,p.y);return vec4(d-.0025*bd,bd,0.,0.);}`, mat: o.mat || `if(x.x>.5)leather(m,N,s,${v3(o.band || [.03, .018, .012])},.2,.4);else felt(m,N,s,${v3(o.color)});` });
    if (o.pom) { it.pom = K.part(o.name + ':pom', { box: [[-.034, -.034, -.034], [.034, .034, .034]], h: .0016, map: 'vec4 map(vec3 p){return vec4(length(p)-.026,0.,0.,0.);}', mat: `felt(m,N,s,${v3(U.mul(o.pom, .6))});` }); K.fur(it.pom, { n: 30000, len: .036, lay: .05, curl: .5, clump: .008, droop: .15, color: v3(o.pom), dens: 40 }); }
    if (o.trim) K.trim(o.name + ':trim', { rN: .019 * k0, rB: .025 * k0, fur: .031 * k0, per: 1.02 * k0, ang: 155, color: o.trim, at: (P, u) => { const a = u * TAU, c = Math.cos(a), s = Math.sin(a), f = (o.frame || (Q => Q.head))(P); return { c: U.pt(f, U.mul([s * .1450, .244 + .037 * c, c * .1420 - .002], k0)), n: U.dir(f, U.norm([s, .16 * c + .06, c])), b: U.dir(f, U.norm([-s * .10, 1, -.22 - c * .10])) }; } });
    it.set = (h, k, sw) => { k = k || 1; if (it.cap) { it.cap.at(h, k); pomAt.p = U.pt(h, U.mul([0, .405, -.004], k)); pomAt.y = h.y; } if (it.brim) it.brim.at(h, k); if (it.sock) { it.under.at(h, k); const z = [0, 0, 0], [s1, s2, s3] = sw || [z, z, z], damp = v => [v[0], v[1] > 0 ? v[1] * .3 : v[1], v[2]], a1 = damp(s1), a2 = damp(s2), H = it.pts, pts = H.map((q, i) => U.mad(U.pt(h, U.mul(q.slice(0, 3), k)), i <= 3 ? a1 : i === 4 ? U.lerp3(a1, a2, .5) : i === 5 ? U.lerp3(a2, s3, .4) : s3, [0, .05, .20, .50, .70, .90, 1][i])); for (let i = 1; i < 7; i++) { const L0 = U.len(U.sub(H[i], H[i - 1])) * k, d = U.sub(pts[i], pts[i - 1]); pts[i] = U.mad(pts[i - 1], d, L0 / U.len(d)); } it.sock.set(pts.map((q, i) => [...q, H[i][3] * k]), h.z); const T = U.norm(U.sub(pts[6], pts[5])); pomAt.p = U.mad(pts[6], T, .034 * k); } if (it.pom) { it.pom.at(U.at(pomAt.p, h), k); if (sw) it.pom.fur.sway(U.mul(sw[2], .12)); } }; return it;
  };
  /* K.lantern({ metal: [r,g,b] specular colour, size }) : a glazed storm lantern hanging from its handle. .set(handleFrame, brightness, lean) ; .light = where the flame burns = your key.pos */
  K.lantern = function (o) {
    o = Object.assign({ name: 'lantern', metal: [.86, .60, .255], grime: .15, size: 1 }, o || {}); const kz = o.size, S = v => v.map(p => p.map(x => x * kz)), it = { light: [0, 0, 0] };
    const body = K.mesh(o.name, m => { [[[.0005, -.080], [.008, -.0808], [.0118, -.0845], [.0122, -.089], [.0095, -.0935], [.0100, -.096], [.020, -.0985], [.033, -.103], [.0435, -.1095], [.0485, -.116], [.0490, -.119], [.0475, -.1210], [.0350, -.1215]], [[.0350, -.1215], [.0335, -.125], [.0335, -.1345], [.0360, -.1365], [.0470, -.1385], [.0535, -.1430], [.0545, -.1470], [.0530, -.1510], [.0460, -.1530], [.0405, -.1535], [.0395, -.1570], [.0365, -.1572]], [[.0365, -.2430], [.0420, -.2432], [.0440, -.2455], [.0520, -.2470], [.0560, -.2505], [.0560, -.2550], [.0500, -.2580], [.0500, -.2610], [.0600, -.2650], [.0660, -.2715], [.0675, -.2790], [.0675, -.2940], [.0650, -.3010], [.0600, -.3045], [.0560, -.3050], [.0005, -.3050]], [[.0002, -.2215], [.0060, -.2225], [.0075, -.2260], [.0140, -.2300], [.0230, -.2370], [.0300, -.2415], [.0365, -.2430]]].forEach(P => m.lathe(S(P), 0));
      for (const s of [1, -1]) { m.pipe(S([[s * .0480, -.268, 0], [s * .0660, -.2660, 0], [s * .0775, -.2560, 0], [s * .0800, -.2380, 0], [s * .0800, -.1750, 0], [s * .0790, -.1480, 0], [s * .0700, -.1330, 0], [s * .0560, -.1290, 0], [s * .0320, -.1290, 0]]), .0058 * kz, 0, false, 60); m.pipe(S([[s * .0755, -.1560, 0], [s * .0880, -.1560, 0]]), .0040 * kz, 0); }
      m.pipe(S([[-.0870, -.1560, 0], [-.0960, -.1320, 0], [-.1000, -.0950, 0], [-.0950, -.0520, 0], [-.0760, -.0170, 0], [-.0500, -.0010, 0], [-.0400, 0, 0], [.0400, 0, 0], [.0500, -.0010, 0], [.0760, -.0170, 0], [.0950, -.0520, 0], [.1000, -.0950, 0], [.0960, -.1320, 0], [.0870, -.1560, 0]]), .0027 * kz, 0, false, 120); m.pipe(S([[-.044, 0, 0], [0, 0, 0], [.044, 0, 0]]), .0092 * kz, 1); m.ring(.0545 * kz, -.180 * kz, .0013 * kz, 0); m.ring(.0545 * kz, -.220 * kz, .0013 * kz, 0); for (let i = 0; i < 4; i++) { const a = (i + .5) / 4 * TAU, c = Math.cos(a), s = Math.sin(a); m.pipe(S([[c * .044, -.247, s * .044], [c * .0535, -.235, s * .0535], [c * .0560, -.200, s * .0560], [c * .0535, -.165, s * .0535], [c * .044, -.150, s * .044]]), .0013 * kz, 0, false, 24); } },
      { cast: 'md', uniforms: { fl: [0, 0, 0] }, mat: `if(x.x>.5){wood(m,N,s,vec3(.20,.10,.04),vec3(1,0,0));}else{float y=o.y/${num(kz)};float cr=max(max(g1(y+.1225,.004),g1(y+.136,.0035)),max(g1(y+.2595,.004),max(g1(y+.2445,.003),g1(y+.0945,.003))));metal(m,N,s,${v3(o.metal)},.25,${num(o.grime)}+.7*cr);m.ao=1.-.55*cr;vec3 L=fl-s.P;float d=length(L);L/=d;m.emit+=uLampCol.rgb*m.f0*sat(dot(N,L)*.8+.2)*.55/(d*18.+.3);vec3 R=reflect(-s.V,N);float k=dot(normalize(R*vec3(1.,.42,1.)),normalize(uEyl.xyz*vec3(1.,.42,1.)));m.emit+=m.f0*m.ao*(uLampCol.rgb*pow(sat(.45-.55*R.y),2.)*.13+vec3(1.,.90,.76)*uEyl.w*(.42*smoothstep(.74,.98,k)+.085*sq(k*.5+.5)));}` });
    const bars = K.mesh(o.name + ':bars', m => { for (const s of [1, -1]) m.pipe(S([[s * .08, -.262, 0], [s * .08, -.175, 0], [s * .079, -.148, 0]]), .0042 * kz, 0); }, { cast: 'l', mat: 'metal(m,N,s,vec3(.5),.4,.2);' }); // only the side tubes throw bars of shadow; the tank would black out the ground
    const pr = [[.0355, -.1560], [.0400, -.1600], [.0455, -.1700], [.0495, -.1830], [.0508, -.1970], [.0498, -.2110], [.0465, -.2250], [.0420, -.2370], [.0385, -.2430]], gl = K.mesh(o.name + ':glass', m => m.lathe(S(Array.from({ length: 41 }, (_, i) => U.crv(pr.map(p => [p[0], p[1], 0]), i / 40).slice(0, 2)))), { glass: true, tint: [1, .85, .6] }), fire = K.flame({ h: .053 * kz });
    it.set = (f, b, lean) => { body.at(f); bars.at(f); gl.at(f); it.light = U.pt(f, [0, -.196 * kz, 0]); body.U.fl = it.light; fire.set(U.pt(f, [0, -.2195 * kz, 0]), b === undefined ? 1 : b, lean); }; it.flameAt = f => U.pt(f, [0, -.196 * kz, 0]); return it;
  };

  // for KIT.breath: K.breath([times], KIT.mouth()) ; pass a function when the person is not P itself
  K.mouth = (pick, k) => P => { const h = (pick ? pick(P) : P).head; return { m: U.pt(h, U.mul([0, .012, .165], k || 1)), d: U.norm(U.add(h.z, [0, -.15, 0])) }; };
  // where a closed hand holds something: K.grip(P.arms[0], size). Hang a lantern there with K.hang(point, yaw, swing offset from RIG.springs)
  K.grip = (a, k) => U.pt(a.hand, U.mul([-a.s * .030, -.100, 0], k || 1));
  K.hang = (p, yaw, sw) => { sw = sw || [0, 0, 0]; return U.at(p, U.chain(U.rotX(U.clamp(-sw[2] * 4, -.6, .6)), U.rotZ(U.clamp(sw[0] * 4, -.6, .6)), U.rotY(yaw || 0))); };

  // ---------------------------------------------------------------- a whole person
  /* const man = KIT.person({ rig: RIG.walk(...) | RIG.stand(...), face, eyes, hair, brows, beard, moustache, hat, coat, trousers, boots, hands, scarf, collar, cuffs, hem, buttons, act: P => ({ blink, smile, brow, look }), pick: P => P.other })
     builds everything and poses it every sub-frame. null or missing = not there. Colours are linear [r,g,b]. */
  K.person = function (o) {
    const k = o.rig.o.size, pick = o.pick || (P => P), nm = o.name || 'person', M = { o }, N = s => nm + ':' + s, hairC = (o.hair && o.hair.color) || (o.beard && o.beard.color) || (o.brows && o.brows.color) || [.05, .03, .02], z3 = [0, 0, 0], vis = o.vis;
    const spr = R.springs({ b1: { p: P => U.pt(pick(P).head, U.mul([0, -.10, .10], k)), w: 13, z: .30, k: .55 }, b2: { p: P => U.pt(pick(P).head, U.mul([0, -.20, .14], k)), w: 9.5, z: .24, k: .50 }, bly: { p: P => U.pt(pick(P).bel, U.mul([0, .08, .2], k)), w: 21, z: .24, k: .55 }, h1: { p: P => U.pt(pick(P).head, U.mul([-.05, .38, 0], k)), w: 15, z: .34, k: .6 }, h2: { p: P => U.pt(pick(P).head, U.mul([-.14, .37, 0], k)), w: 11, z: .26, k: .7 }, h3: { p: P => U.pt(pick(P).head, U.mul([-.21, .23, .03], k)), w: 8.5, z: .20, k: .8 } }); let sp = {};
    K.update((P, S) => { sp = spr(P.t, S.sh); const Q = pick(P); Q.t = P.t; if (Q.rootZ === undefined) Q.rootZ = P.rootZ || 0; M.coat.set(Q, S, { bly: sp.bly }); M.face.set(Q.head, o.act ? o.act(P) : {}, k); }); // first of all: hair, trims and scarf sit on what this has just posed
    const F_ = M.face = K.face(Object.assign({ name: N('face') }, o.face || {}, { eyes: Object.assign({ vis }, o.eyes || {}), scalp: o.hair ? hairC : null })); const G_ = (n, L, c, w) => K.groom(F_, N(n), L, { color: c, size: k, width: (w || .00054), vis, frame: P => pick(P).head, chest: P => pick(P).che, loose: () => [sp.b1 || z3, sp.b2 || z3] });
    if (o.beard) { const L = K.beardLocks(F_, o.beard); G_('beard', L, o.beard.color || hairC); } if (o.moustache) G_('moustache', K.moustacheLocks(F_, o.moustache), o.moustache.color || hairC); if (o.brows !== null) G_('brows', K.browLocks(F_, o.brows || {}), (o.brows && o.brows.color) || hairC, .00046); if (o.hair) G_('hair', K.hairLocks(F_, Object.assign({ under: !!o.hat }, o.hair)), hairC);
    const hat = o.hat && K.hat(Object.assign({ name: N('hat'), size: k, frame: P => pick(P).head }, o.hat)), c0 = Object.assign({ color: [.12, .10, .09] }, o.coat || {}), cm = c0.mat || `wool(m,N,s,${v3(c0.color)});`, coat = M.coat = K.coat(Object.assign({}, c0, { name: N('coat'), mat: cm, size: k, vis, pick }));
    const RS = [.012, .088, .104, .102, .097, .092, .088, .086, .086, .089, .091, .080].map(v => v * k * U.lerp(.82, 1, U.clamp(coat.o.belly + .1, 0, 1)) * (c0.sleeve || 1)), sl = [0, 1].map(i => K.tube(N('sleeve' + i), { rad: RS, range: [-.098, 1, 0, 0], seed: i ? 3.7 : 8.2, mat: c0.sleeveMat || cm, uniforms: c0.uniforms, vis })), tr = o.trousers === null ? null : Object.assign({ color: [.06, .055, .06], full: 1 }, o.trousers || {}), sh = o.boots && o.boots.tall < .2, bootsIn = !sh;
    const tl = tr && [0, 1].map(i => K.tube(N('leg' + i), { rad: (bootsIn ? [.115, .118, .116, .113, .112, .112, .108, .078, .062, .058, .056, .056] : [.112, .112, .108, .104, .100, .096, .092, .088, .084, .080, .078, .076]).map(v => v * k * tr.full * U.lerp(.86, 1, coat.o.belly)), range: [-.06, bootsIn ? .74 : .93, 0, 0], seed: i ? 5.1 : 1.3, mat: tr.mat || `wool(m,N,s,${v3(tr.color)});`, vis }));
    const boots = o.boots !== null && K.boots(Object.assign({ name: N('boot') }, o.boots || {})), hands = o.hands !== null && K.hands(Object.assign({ name: N('hand') }, o.hands || {}));
    const ringC = (a, y, r) => { const c = Math.cos(a), s = Math.sin(a), q = U.mul; const p = [s * r[0], y - .020 * c, c * r[1] + .004], n = U.norm([s, .55, c]), e = coat.def(p), e2 = coat.def(U.mad(p, n, .05)), e3 = coat.def(U.add(p, [-s * .03, .05, -c * .03])); return { c: e, n: U.norm(U.sub(e2, e)), b: U.norm(U.sub(e3, e)) }; };
    if (o.collar) K.trim(N('collar'), { rN: .028 * k, rB: .034 * k, fur: .034 * k, per: .95 * k, ang: 150, color: o.collar, vis, at: (P, u) => ringC(u * TAU, 1.118, [.150, .137]) });
    if (o.scarf) { const s = o.scarf, mat = s.mat || `knit(m,N,s,${s.stripe ? `mix(${v3(s.color)},${v3(s.stripe)},step(.5,fract(o.x*9.)))` : v3(s.color)},vec2(o.y/.0085,o.x/.0085),s.B,s.T,.0085);`; [[1.118, .152, .140, .034], [1.158, .140, .130, .030]].forEach((q, i) => K.trim(N('scarf' + i), { rN: q[3] * .8 * k, rB: q[3] * 1.15 * k, fur: 0, per: .95 * k, mat, folds: .010, vis, at: (P, u) => ringC(u * TAU + (i ? .25 : 0) * Math.sin(u * TAU), q[0] + .016 * Math.sin(u * TAU + i * 2.4), [q[1], q[2]]) })); if (s.tail !== 0) { const tl = K.sock(N('scarftail'), { mat: mat.replace('fract(o.x*9.)', 'fract(o.y*9.)').replace('vec2(o.y/.0085,o.x/.0085),s.B,s.T', 'vec2(o.x/.0085,o.y/.0085),s.T,-s.B'), folds: .6, vis }); K.update(() => { const top = coat.frame(.42, 1.07, .035), dn = i => coat.frame(.42 + .02 * i, 1.07 - .055 * i, .040 + .004 * i); tl.set([0, 1, 2, 3, 4, 5, 6].map(i => { const f = dn(i * (s.tail || 1)); const p = U.add(f.o, U.mul(sp.b1 || z3, .5 * (i / 6) ** 2)); return [...p, (i === 6 ? .020 : .034) * k]; }), top.z); }); } }
    if (o.hem && coat.o.len) K.trim(N('hem'), { rN: .019 * k, rB: .043 * k, fur: .034 * k, per: 2.6 * k, n: 100000, ang: 180, color: o.hem, vis, at: (P, u) => coat.hem(u) });
    if (o.placket) { const c = o.placket; K.trim(N('placket'), { closed: false, rN: .010 * k, rB: .027 * k, fur: .024 * k, per: .40 * k, ang: 105, color: c, vis, at: (P, u) => { const f = coat.frame(0, U.lerp(1.10, c0.belt ? .735 : .70, u), .003); return { c: f.o, n: f.z, b: f.x }; } }); if (coat.o.len) K.trim(N('placket2'), { closed: false, rN: .010 * k, rB: .027 * k, fur: .024 * k, per: .24 * k, ang: 105, color: c, vis, at: (P, u) => { const NV = coat.NV, v0 = c0.belt ? 3 : .4, v = v0 + (NV - 3.2 - v0) * u, j = Math.floor(v), f = v - j, m = coat.NU / 2, p = U.lerp3(coat.skPt(m, j), coat.skPt(m, j + 1), f), t = U.norm(U.sub(coat.skPt(m + 2, j), coat.skPt(m - 2, j))), d = U.norm(U.sub(coat.skPt(m, j + 1), coat.skPt(m, Math.max(j - 1, 0)))); let n = U.norm(U.cross(t, d)); if (U.dot(n, U.sub(p, pick(P).pel.o)) < 0) n = U.mul(n, -1); return { c: U.mad(p, n, .003), n, b: t }; } }); }
    if (o.cuffs) [0, 1].forEach(q => K.trim(N('cuff' + q), { rN: .017 * k, rB: .034 * k, fur: .032 * k, per: .62 * k, color: o.cuffs, vis, at: (P, u) => { const A = pick(P).arms[q], T = U.norm(U.sub(A.wri, A.elb)), du = U.norm(U.sub(A.elb, A.sho)); let x = U.cross(du, T); x = U.len(x) > .03 ? U.norm(x) : U.norm(U.cross(T, [0, 0, 1])); const e = U.cross(x, T), a = u * TAU, d = U.add(U.mul(e, Math.cos(a)), U.mul(x, Math.sin(a))); return { c: U.mad(U.mad(A.wri, T, -.006 * k), d, .076 * k), n: d, b: T }; } }));
    if (o.bootTops) [0, 1].forEach(q => K.trim(N('boottop' + q), { rN: .018 * k, rB: .027 * k, fur: .031 * k, per: .66 * k, color: o.bootTops, vis, at: (P, u) => { const f = pick(P).legs[q].shin, a = u * TAU, d = U.add(U.mul(f.x, Math.sin(a)), U.mul(f.z, Math.cos(a))); return { c: U.mad(U.pt(f, U.mul([0, .194, -.010], k)), d, .086 * k), n: d, b: f.y }; } }));
    const btn = o.buttons ? Array.from({ length: o.buttons.n || 4 }, (_, i) => K.mesh(N('button' + i), m => m.lathe([[.0002, .0062], [.006, .0060], [.0085, .0068], [.0125, .0062], [.0140, .0035], [.0135, 0]].map(p => [p[0] * k, p[1] * k])), { vis, mat: o.buttons.mat || `metal(m,N,s,${v3(o.buttons.color || [.86, .60, .255])},.28,.2);` })) : [];
    const buckle = c0.belt && c0.buckle !== null ? K.mesh(N('buckle'), m => { const w = .040 * k, h = .032 * k, r = .0058 * k; m.pipe([[-w, -h, 0], [0, -h, 0], [w, -h, 0], [w, 0, 0], [w, h, 0], [0, h, 0], [-w, h, 0], [-w, 0, 0]], r, 0, true, 80); m.pipe([[-w * 1.02, 0, r], [0, 0, r * 1.6], [w * .7, 0, r * 1.2]], r * .6, 0); }, { vis, mat: `metal(m,N,s,${v3(c0.buckle || [.86, .60, .255])},.26,.15);` }) : null;
    K.update((P, S) => {
      const Q = pick(P), ang = (a, b, c) => Math.acos(U.clamp(U.dot(U.norm(U.sub(b, a)), U.norm(U.sub(c, b))), -1, 1)); Q.arms.forEach((a, i) => sl[i].set(a.sho, a.elb, a.wri, { bend: U.clamp(ang(a.sho, a.elb, a.wri) / 1.3, .2, 1.12), drape: 1, cuff: 1 })); if (tl) Q.legs.forEach((l, i) => tl[i].set(l.hip, l.knee, l.ank, { bend: U.clamp(ang(l.hip, l.knee, l.ank) / 1.3, .2, 1.2), drape: 0, cuff: 1 }));
      if (boots) boots.set(Q.legs, k); if (hands) hands.set(Q.arms, k); if (hat) hat.set(Q.head, k, [sp.h1 || z3, sp.h2 || z3, sp.h3 || z3]); btn.forEach((b, i) => b.at((f => U.frame(f.o, f.x, f.z, U.mul(f.y, -1)))(coat.frame(0, U.lerp(1.06, .77, btn.length > 1 ? i / (btn.length - 1) : .5), .004)))); if (buckle) buckle.at(coat.frame(0, .684, .016));
    });
    M.hat = hat; M.springs = () => sp; return M;
  };
})();

``````

</details>

<details>
<summary>kit/engine/rig.js</summary>

``````js
'use strict';
/* Motion: planted feet, limbs, springs. Feet are solved first, in the world; the body rides on them. */
(function () {
  const U = window.U, D = U.D, TAU = Math.PI * 2, R = window.RIG = {};
  // two-bone limb: returns the middle joint. pole = direction the elbow or knee points
  R.ik = function (a, c, l1, l2, pole) {
    const d = U.sub(c, a), L = Math.max(U.len(d), 1e-5), M = l1 + l2, ds = .05 * M, da = M - ds; if (L > da) { const k = L / (da + ds * (1 - Math.exp(-(L - da) / ds))); l1 *= k; l2 *= k; } // near full reach the limb gives a little instead of snapping straight
    const n = U.mul(d, 1 / L), x = (L * L + l1 * l1 - l2 * l2) / (2 * L), h = Math.sqrt(Math.max(l1 * l1 - x * x, 1e-8)); const p = U.norm(U.sub(pole, U.mul(n, U.dot(pole, n)))); return U.add(U.mad(a, n, x), U.mul(p, h));
  };
  // a frame at joint a whose -y runs to b; z follows the hint. Use it to hang sculpted limbs (rest pose pointing down) on joints
  R.bone = (a, b, zhint) => { const y = U.norm(U.sub(a, b)), x = U.norm(U.cross(y, zhint || [0, 0, 1])); return U.frame(a, x, y, U.cross(x, y)); };

  /* ---- one foot of a walk, straight along +z, on the plane y = 0.
     canonical adult-toon numbers (cycle 1.2 s, step .43 m, foot .30 m long), scaled by size, step and stride */
  const FT = { ank: [0, .10, 0], ball: [0, .012, .122], tip: [0, .010, .222], heel: [0, 0, -.085] }, CT = 1.2, CL = .43, ST = .76;
  const toeUp = U.curve([[0, 21, -150], [.05, 13], [.10, 3], [.135, 0, 0]]), sink = U.curve([[0, .056, -.85], [.05, .017], [.10, .002], [.135, 0, 0]]), heelUp = U.curve([[.40, 0, 0], [.50, 5.5], [.60, 19], [.70, 41], [.76, 55, 170]]), toeRoll = U.curve([[.58, 0, 0], [.68, 6], [.76, 18, 170]]);
  function stance(tau) {
    if (tau < .135) { const p = -toeUp(tau) * D, h = [0, sink(tau), FT.heel[2]]; return { a: U.add(h, U.dir(U.rotX(p), U.sub(FT.ank, FT.heel))), p, b: 0 }; }
    const p = heelUp(tau) * D, q = toeRoll(tau) * D, ball = U.add(FT.tip, U.dir(U.rotX(q), U.sub(FT.ball, FT.tip))); return { a: U.add(ball, U.dir(U.rotX(p), U.sub(FT.ank, FT.ball))), p, b: q - p };
  }
  const sA = stance(ST), sA0 = stance(ST - .004), sB = stance(0), sB1 = stance(.004), dv = (a, b, f) => (f(b) - f(a)) / .004, SW = CT - ST;
  const swZ = U.curve([[0, sA.a[2], dv(sA0, sA, s => s.a[2])], [.12, .275], [.22, .505], [.34, .755], [SW, sB.a[2] + 2 * CL, .22]]), swY = U.curve([[0, sA.a[1], dv(sA0, sA, s => s.a[1])], [.11, .300], [.21, .292], [.33, .232], [SW, sB.a[1], dv(sB, sB1, s => s.a[1])]]);
  const swP = U.curve([[0, sA.p, 1.6], [.10, 56 * D], [.21, 26 * D], [.33, -9 * D], [SW, sB.p, dv(sB, sB1, s => s.p) * .3]]), swB = U.curve([[0, sA.b, 0], [.12, -10 * D], [.19, 4 * D], [.30, 0], [SW, 0, 0]]);

  /* R.walk({ size, step, stride, width, out, t0, lift, lean, bounce, sway, armSwing, skeleton }) : a two-legged walk
     size 1 = about 1.5 m tall. step = seconds per step, stride = metres per step. Lengths in skeleton are for size 1.              */
  R.walk = function (o) {
    o = Object.assign({ size: 1, step: .6, stride: 0, width: .098, out: 5, t0: .15, lift: 1, lean: 1, bounce: 1, sway: 1, armSwing: 1, ahead: .215 }, o || {}); const k = o.size, T = o.step * 2, tk_ = CT / T, L = o.stride || CL * k, q = L / k / CL, v = L / o.step;
    const sk = Object.assign({ pel: [0, .56, 0], waist: [0, .70, -.01], chest: [0, .90, -.01], head: [0, 1.20, .025], sho: [.228, 1.05, -.012], hip: .094, thigh: .252, shin: .238, up: .245, fore: .225 }, o.skeleton || {}); for (const n in sk) sk[n] = Array.isArray(sk[n]) ? U.mul(sk[n], k) : sk[n] * k;
    const W = { o, k, T, H: o.step, L, v, rest: sk, foot: {}, stance: ST / tk_, t0: o.t0 }; for (const n in FT) W.foot[n] = U.mul(FT[n], k);
    const stretch = (sB.a[2] + 2 * CL * q - sA.a[2]) / (sB.a[2] + 2 * CL - sA.a[2]);
    // side +1 = left (+x), -1 = right. off = phase offset in cycles, zo = metres ahead (for more than two legs)
    W.footAt = function (side, t, off, zo, wx) {
      const t0 = o.t0 + (off === undefined ? (side > 0 ? 0 : .5) : off) * T, n = Math.floor((t - t0) / T), tau = t - t0 - n * T, tk = t0 + n * T, c = tau * tk_, Z = v * tk + o.ahead * k + (zo || 0); let s, x = side * (wx === undefined ? o.width * k : wx), air = 0;
      if (o.still) return (yaw => { const a = [x, FT.ank[1] * k, o.ahead * 0 + (zo || 0)], f = U.at(a, U.rotY(yaw)); return { side, tau: 9, n: 0, tk: -9, Z: a[2], x, yaw, ank: a, frame: f, sole: U.pt(f, U.mul(W.foot.ank, -1)), p: 0, bend: 0, air: 0 }; })(side * o.out * D);
      if (c <= ST) s = stance(c); else { const u = c - ST; air = u / SW; s = { a: [0, U.lerp(FT.ank[1], swY(u), 1) + (o.lift - 1) * .12 * Math.sin(Math.PI * air), sA.a[2] + (swZ(u) - sA.a[2]) * stretch], p: swP(u), b: swB(u) }; x += side * .014 * k * Math.sin(Math.PI * air); }
      const yaw = side * o.out * D, az = s.a[2] * k, ank = [x + Math.sin(yaw) * (az - (air ? 2 * L * U.sss(0, 1, air) : 0)), s.a[1] * k, Z + (air ? az : Math.cos(yaw) * az)], f = U.at(ank, U.compose(U.rotY(yaw), U.rotX(s.p)));
      return { side, tau, n, tk, Z, x, yaw, ank, frame: f, sole: U.pt(f, U.mul(W.foot.ank, -1)), p: s.p, bend: s.b, air };
    };
    // every print pressed at or before t: what KIT.ground({prints}) and KIT.stepPuffs need
    W.legs = [{ side: 1 }, { side: -1 }];
    W.prints = function (t, count) {
      const out = []; if (o.still) return W.legs.map((g, i) => ({ id: i, side: g.side, tk: -9, tau: 9, x: g.side * o.width * k, z: 0, yaw: g.side * o.out * D, scale: k, stance: 99, heel: 0, slope: 0, toe: 0 })); W.legs.forEach((g, gi) => { const off = g.off === undefined ? (g.side > 0 ? 0 : .5) : g.off, t0 = o.t0 + off * T, n = Math.floor((t - t0) / T); for (let i = 0; i < (count || 14); i++) { const tk = t0 + (n - i) * T, tau = t - tk; const p = { id: (n - i) * 8 + gi + 800, side: g.side, tk, tau, x: g.side * (g.wx === undefined ? o.width * k : g.wx), z: v * tk + o.ahead * k + (g.zo || 0), yaw: g.side * o.out * D, scale: k * (g.scale || 1), stance: W.stance, heel: 0, slope: 0, toe: tau > W.stance ? U.ss(0, .10, tau - W.stance) : 0 };
          if (tau < .135 / tk_) { const f = W.footAt(g.side, t, g.off, g.zo, g.wx).frame, a = U.pt(f, U.sub(W.foot.heel, W.foot.ank)), b = U.pt(f, U.sub([0, 0, .15 * k], W.foot.ank)); p.heel = a[1]; p.slope = (b[1] - a[1]) / (.235 * k); } out.push(p); } }); return out.sort((a, b) => b.tk - a.tk);
    };
    W.steps = (a, b) => W.prints(b, Math.ceil((b - a) / T) + 2).filter(p => p.tk >= a && p.tk <= b).map(p => p.tk).sort((x, y) => x - y); // heel strikes between a and b, for the sound plan
    /* body frames at time t. act = { look:[yaw,pitch,roll] degrees, handL / handR: [x,y,z] metres from the root (IK, for holding things), elbowL / elbowR: pole } */
    W.kin = function (t, act) {
      act = act || {}; const ph = (t - o.t0) / T, C = o.still ? () => 0 : x => Math.cos(TAU * x), N = o.still ? () => 0 : x => Math.sin(TAU * x), t2 = U.mod(t - o.t0, W.H) / W.H, P = { t, ph, rootZ: v * t, act };
      const still = o.still, bre = Math.sin(t * 1.9), bob = still ? .0025 * k * bre : (-.021 * C(t2 - .21) - .0065 * Math.cos(2 * TAU * (t2 - .21))) * k * o.bounce, sway = still ? .014 * k * o.sway * Math.sin(t * .62 + 1) : .034 * k * o.sway * N(ph - .04), surge = still ? .004 * k * Math.sin(t * .5) : .009 * k * N(t2 - .62);
      const pel = P.pel = U.at([sway, sk.pel[1] + .004 * k + bob, P.rootZ + surge], U.euler(-7 * D * C(ph - .02), (4.5 + 1.2 * C(t2 - .1)) * D * o.lean, 4.2 * D * o.sway * N(ph - .01)));
      const cy = 8 * D * C(ph - .05), cp = (5.5 + 2 * C(t2 - .30)) * D * o.lean, cr = -3.4 * D * o.sway * N(ph - .02), ch = U.euler(cy, cp, cr), mid = U.nlerp(U.at([0, 0, 0], pel), ch, .5);
      const bel = P.bel = U.at(U.pt(pel, U.sub(sk.waist, sk.pel)), mid), che = P.che = U.at(U.pt(bel, U.sub(sk.chest, sk.waist)), ch), lk = act.look || [0, 0, 0];
      P.head = U.at(U.pt(che, U.sub(sk.head, sk.chest)), U.euler(cy * .22 + lk[0] * D, (1.6 + 1.3 * C(t2 - .42)) * D + lk[1] * D, cr * .35 + lk[2] * D + .8 * D * N(ph - .12)));
      P.legs = [1, -1].map(s => { const f = W.footAt(s, t), hip = U.pt(pel, [s * sk.hip, 0, 0]), knee = R.ik(hip, f.ank, sk.thigh, sk.shin, [s * .10, .25, 1]), sd = U.norm(U.sub(knee, f.ank)), sx = U.dir(U.rotY(f.yaw), [1, 0, 0]), z = U.norm(U.cross(sx, sd)); return { s, foot: f, hip, knee, ank: f.ank, shin: U.frame(f.ank, U.cross(sd, z), sd, z) }; });
      const twist = (f, s) => { const a = (s > 0 ? act.twistL : act.twistR) || 0, b = (s > 0 ? act.bendL : act.bendR) || 0; return a || b ? U.compose(f, U.chain(U.rotY(a * D), U.rotX(b * D))) : f; }; // turn the palm, tilt the hand
      P.arms = [1, -1].map(s => { // [left, right]; frames: hand -y = fingers
        const sho = U.pt(che, [s * sk.sho[0], sk.sho[1] - sk.chest[1] + .006 * k * C(t2 - .3), sk.sho[2] - sk.chest[2]]), h = s > 0 ? act.handL : act.handR;
        if (h) { const rel = U.sub(che.o, [0, sk.chest[1], P.rootZ]), wri = [h[0] + rel[0] * .75, h[1] + rel[1] * .62, P.rootZ + h[2] + rel[2] * .5], elb = R.ik(sho, wri, sk.up, sk.fore, (s > 0 ? act.elbowL : act.elbowR) || [s * .75, -.85, -.25]); return { s, sho, elb, wri, hand: twist(R.bone(wri, U.add(wri, U.sub(wri, elb)), [0, 0, 1]), s) }; }
        const c = s * o.armSwing, sw = C(ph - .055) * c, sw2 = C(ph - .12) * c, sw3 = C(ph - .19) * c; // opposite the same-side leg; elbow and hand trail
        const a = U.compose(U.at(sho, che), U.chain(U.rotX((-4 + 23 * sw) * D), U.rotZ(s * (act.armOut === undefined ? 22 : act.armOut) * D))), elb = U.pt(a, [0, -sk.up, 0]), f = U.compose(U.at(elb, a), U.chain(U.rotX((-30 + 15 * sw2) * D), U.rotZ(-s * 12 * D))), wri = U.pt(f, [0, -sk.fore, 0]); return { s, sho, elb, wri, hand: twist(U.compose(U.at(wri, f), U.rotX((6 + 13 * sw3) * D)), s) };
      });
      return P;
    };
    return W;
  };
  // standing still: breathing, a slow shift of weight, feet planted. Same frames as a walk
  R.stand = o => R.walk(Object.assign({ still: true, width: .115, out: 14, lean: .3 }, o || {}, { stride: 1e-6 }));
  /* four legs: feet only, plus hips and knees from hip points the caller moves with the body. gait: 'walk' | 'trot' */
  R.quad = function (o) {
    const W = R.walk(Object.assign({ width: .07, out: 0 }, o)), g = o.gait === 'trot' ? [0, .5, .5, 0] : [0, .5, .25, .75], len = o.length || .5 * W.k; W.legs = [{ side: 1, off: g[0], zo: -len / 2 }, { side: -1, off: g[1], zo: -len / 2 }, { side: 1, off: g[2], zo: len / 2 }, { side: -1, off: g[3], zo: len / 2 }];
    W.feet = t => W.legs.map(l => W.footAt(l.side, t, l.off, l.zo)); return W; // order: hind left, hind right, fore left, fore right
  };

  // ---- loose things. springs({ tail: { p: P => point it hangs from, w: speed (rad/s), z: damping, k: amount } }) baked once per shot from 3 s before it
  R.springs = function (defs) {
    const K = window.KIT, bank = {}, hz = 240, dt = 1 / hz, names = Object.keys(defs);
    const bake = sh => {
      const S = K.mv.shots[sh], a = S.a - 3, n = Math.ceil((S.b + .2 - a) * hz), out = { a, n, d: {} }, st = {}; for (const k of names) { out.d[k] = new Float32Array(n * 3); st[k] = { o: [0, 0, 0], v: [0, 0, 0] }; }
      for (let i = 0; i < n; i++) { const P = K.mv.pose(a + i * dt, sh, true); for (const k of names) { const s = st[k], q = Object.assign({ w: 13, z: .28, k: .8 }, defs[k]), p = q.p(P); if (s.p2) for (let c = 0; c < 3; c++) { const ac = (p[c] - 2 * s.p1[c] + s.p2[c]) / (dt * dt); s.v[c] += dt * (-q.w * q.w * s.o[c] - 2 * q.z * q.w * s.v[c] - ac * q.k); s.o[c] += dt * s.v[c]; out.d[k][i * 3 + c] = s.o[c]; } s.p2 = s.p1; s.p1 = p; } } return out;
    };
    return (t, sh) => { const B = bank[sh] || (bank[sh] = bake(sh)), x = U.clamp((t - B.a) * hz, 0, B.n - 2), i = Math.floor(x), f = x - i, r = {}; for (const k of names) { const d = B.d[k]; r[k] = [0, 1, 2].map(c => d[i * 3 + c] * (1 - f) + d[(i + 1) * 3 + c] * f); } return r; }; // offsets in metres: add them to whatever trails
  };
  // a jump or hop as pure function: crouch, arc, land, settle. returns { y, squash } (squash > 1 = stretched)
  R.hop = function (t, t0, dur, height) { const c = .22 * dur, x = t - t0; if (x < 0) return { y: 0, squash: 1 }; if (x < c) return { y: 0, squash: 1 - .18 * U.ss(0, c, x) }; const a = (x - c) / dur; if (a < 1) return { y: 4 * height * a * (1 - a), squash: U.lerp(.82, 1.10, U.ss(0, .15, a)) * U.lerp(1, .92, Math.sin(Math.PI * a)) }; const s = x - c - dur; return { y: 0, squash: 1 - .20 * Math.exp(-s * 9) * Math.cos(s * 22) * U.ss(-.02, .03, s) }; };
  R.blink = (t, at, h) => { let b = 0; for (const c of at) { const d = t - c; if (d > -.07 && d < .17) b = Math.max(b, d < 0 ? U.ss(-.07, 0, d) : 1 - U.ss(.02, .17, d)); } return b * (h || 1); };
  R.keys = (k, per) => U.curve(k, per); // smooth curve through [time, value, optional slope]
})();

``````

</details>

<details>
<summary>kit/engine/sculpt.js</summary>

``````js
'use strict';
/* Sculpting bench: a GLSL distance field -> dense quad mesh (surface nets), vertices pulled exactly onto the surface,
   true normals, ray-traced cavity occlusion. All on the GPU at load time. */
(function () {
  const G = window.G;
  G.sculptor = function (name, map) {
    const gl = G.gl;
    const head = '#include <sdf>\n#include <noiseV>\n' + map;
    const grid = G.prog(name + ':grid', G.FS, head + `
uniform vec4 org;uniform vec4 dim;uniform float tx;out vec4 o;
void main(){vec2 f=floor(gl_FragCoord.xy);vec2 t=floor(f/dim.xy);vec2 c=f-t*dim.xy;float z=(t.x+t.y*tx)*4.;
vec3 p=org.xyz+vec3(c,z)*org.w;o=vec4(map(p).x,map(p+vec3(0,0,org.w)).x,map(p+vec3(0,0,2.*org.w)).x,map(p+vec3(0,0,3.*org.w)).x);}`);
    const proj = G.prog(name + ':proj', G.FS, head + `
uniform sampler2D tP;uniform vec4 par;layout(location=0) out vec4 o0;layout(location=1) out vec4 o1;layout(location=2) out vec4 o2;
vec3 grad(vec3 p,float e){vec2 k=vec2(1,-1);return (k.xyy*map(p+k.xyy*e).x+k.yyx*map(p+k.yyx*e).x+k.yxy*map(p+k.yxy*e).x+k.xxx*map(p+k.xxx*e).x)/(4.*e);}
void main(){vec3 p=texelFetch(tP,ivec2(gl_FragCoord.xy),0).xyz;float h=par.x;
for(int i=0;i<int(par.y);i++){float d=map(p).x;vec3 g=grad(p,h*.5);p-=clamp(d,-2.*h,2.*h)*g/max(dot(g,g),.3);}
vec3 n=normalize(grad(p,par.w));float occ=0.,wt=0.;float R=par.z;
vec3 a=abs(n.y)<.9?vec3(0,1,0):vec3(1,0,0),tb=normalize(cross(a,n)),bt=cross(n,tb);
if(R>0.){for(int i=0;i<40;i++){float u=(float(i)+.5)/40.,ph=float(i)*2.39996;float r=sqrt(u);vec3 d=normalize(tb*cos(ph)*r+bt*sin(ph)*r+n*sqrt(1.-u));
float t=h*1.5,v=1.;for(int k=0;k<10;k++){float s=map(p+n*h*.6+d*t).x;if(s<h*.12){v=sat(t/R);v*=v;break;}t+=max(s,h*.5);if(t>R)break;}occ+=v;wt+=1.;}occ/=wt;}else occ=1.;
float e=par.w*3.;float cv=(map(p+tb*e).x+map(p-tb*e).x+map(p+bt*e).x+map(p-bt*e).x)/(e*e);
vec4 m=map(p);o0=vec4(p,m.x);o1=vec4(n,occ);o2=vec4(m.yzw,cv);}`);
    const S = { name };
    S.project = function (P, o) { // P: Float32Array xyz*n
      o = o || {}; const n = P.length / 3, w = 1024, h = Math.max(1, Math.ceil(n / w)), d = new Float32Array(w * h * 4);
      for (let i = 0; i < n; i++) { d[i * 4] = P[i * 3]; d[i * 4 + 1] = P[i * 3 + 1]; d[i * 4 + 2] = P[i * 3 + 2]; }
      const tP = G.tex(w, h, { f: 'rgba32f', data: d, linear: false }), T = [0, 1, 2].map(() => G.tex(w, h, { f: 'rgba32f', linear: false })), F = G.fbo(T);
      G.bind(F); gl.disable(gl.DEPTH_TEST); gl.disable(gl.BLEND);
      G.full(proj, { tP, par: [o.h || .001, o.it === undefined ? 4 : o.it, o.ao === undefined ? .05 : o.ao, o.eps || o.h || .001] });
      const R = [0, 1, 2].map(i => G.read(F, i, w, h)); gl.bindFramebuffer(gl.FRAMEBUFFER, null);
      gl.deleteFramebuffer(F.id); for (const t of [tP, ...T]) gl.deleteTexture(t.id);
      const pos = new Float32Array(n * 3), nor = new Float32Array(n * 4), ext = new Float32Array(n * 4);
      for (let i = 0; i < n; i++) { for (let k = 0; k < 3; k++) pos[i * 3 + k] = R[0][i * 4 + k]; for (let k = 0; k < 4; k++) { nor[i * 4 + k] = R[1][i * 4 + k]; ext[i * 4 + k] = R[2][i * 4 + k]; } }
      return { n, pos, nor, ext };
    };
    S.mesh = function (o) {
      const h = o.h, mn = o.min, nx = Math.ceil((o.max[0] - mn[0]) / h) + 1, ny = Math.ceil((o.max[1] - mn[1]) / h) + 1, nz = Math.ceil((o.max[2] - mn[2]) / h) + 1;
      const nt = Math.ceil(nz / 4), tx = Math.min(nt, Math.floor(8192 / nx)), ty = Math.ceil(nt / tx), W = nx * tx, H = ny * ty;
      const T = G.tex(W, H, { f: 'rgba32f', linear: false }), F = G.fbo([T]); G.bind(F); gl.disable(gl.DEPTH_TEST); gl.disable(gl.BLEND);
      G.full(grid, { org: [...mn, h], dim: [nx, ny, nz, 0], tx });
      const D = G.read(F, 0, W, H); gl.bindFramebuffer(gl.FRAMEBUFFER, null); gl.deleteFramebuffer(F.id); gl.deleteTexture(T.id);
      const nxy = nx * ny, g = new Float32Array(nxy * nz);
      for (let z = 0; z < nz; z++) { const q = z >> 2, ox = (q % tx) * nx, oy = Math.floor(q / tx) * ny, c = z & 3; for (let y = 0; y < ny; y++) { let s = ((oy + y) * W + ox) * 4 + c, d = nxy * z + nx * y; for (let x = 0; x < nx; x++, s += 4) g[d++] = D[s]; } }
      const id = new Int32Array(nxy * nz).fill(-1), V = [], I = [], band = h * 5; const co = [0, 1, nx, nx + 1, nxy, nxy + 1, nxy + nx, nxy + nx + 1];
      const ed = [[0, 1], [2, 3], [4, 5], [6, 7], [0, 2], [1, 3], [4, 6], [5, 7], [0, 4], [1, 5], [2, 6], [3, 7]];
      for (let z = 0; z < nz - 1; z++) for (let y = 0; y < ny - 1; y++) for (let x = 0; x < nx - 1; x++) {
        const i = x + nx * y + nxy * z; if (Math.abs(g[i]) > band) continue; let m = 0; for (let k = 0; k < 8; k++) if (g[i + co[k]] < 0) m |= 1 << k; if (m === 0 || m === 255) continue;
        let sx = 0, sy = 0, sz = 0, n = 0;
        for (const [a, b] of ed) { if (((m >> a) & 1) === ((m >> b) & 1)) continue; const va = g[i + co[a]], vb = g[i + co[b]], t = va / (va - vb); sx += (a & 1) + ((b & 1) - (a & 1)) * t; sy += ((a >> 1) & 1) + (((b >> 1) & 1) - ((a >> 1) & 1)) * t; sz += (a >> 2) + ((b >> 2) - (a >> 2)) * t; n++; }
        id[i] = V.length / 3; V.push(mn[0] + (x + sx / n) * h, mn[1] + (y + sy / n) * h, mn[2] + (z + sz / n) * h);
      }
      const quad = (a, b, c, d) => { if (a < 0 || b < 0 || c < 0 || d < 0) return; const dd = (p, q) => (V[p * 3] - V[q * 3]) ** 2 + (V[p * 3 + 1] - V[q * 3 + 1]) ** 2 + (V[p * 3 + 2] - V[q * 3 + 2]) ** 2; if (dd(a, c) < dd(b, d)) I.push(a, b, c, a, c, d); else I.push(b, c, d, b, d, a); };
      for (let z = 1; z < nz - 1; z++) for (let y = 1; y < ny - 1; y++) for (let x = 1; x < nx - 1; x++) {
        const i = x + nx * y + nxy * z, v = g[i]; if (Math.abs(v) > band) continue; const s = v < 0;
        if (s !== (g[i + 1] < 0)) { const a = id[i - nx - nxy], b = id[i - nxy], c = id[i], d = id[i - nx]; s ? quad(a, b, c, d) : quad(d, c, b, a); }
        if (s !== (g[i + nx] < 0)) { const a = id[i - 1 - nxy], b = id[i - 1], c = id[i], d = id[i - nxy]; s ? quad(a, b, c, d) : quad(d, c, b, a); }
        if (s !== (g[i + nxy] < 0)) { const a = id[i - 1 - nx], b = id[i - nx], c = id[i], d = id[i - 1]; s ? quad(a, b, c, d) : quad(d, c, b, a); }
      }
      const M = S.project(new Float32Array(V), { h, it: o.it, ao: o.ao, eps: o.eps }); M.index = new Uint32Array(I); return M;
    };
    return S;
  };
  G.meshGeo = (M, extra) => G.geo({ attrs: Object.assign({ aPos: [M.pos, 3], aNor: [M.nor, 4], aExt: [M.ext, 4] }, extra || {}), index: M.index });
})();

``````

</details>

<details>
<summary>kit/engine/strands.js</summary>

``````js
'use strict';
/* Real strands: fur that grows out of any sculpted part, and combed locks (beards, manes, tails, tassels, eyebrows). */
(function () {
  const G = window.G, U = window.U, F = window.F, K = window.KIT, TAU = Math.PI * 2, num = K.num;
  /* K.fur(part, { n: strands, len: metres or (p, masks, normal) => metres (0 = bald), color: 'vec3 (GLSL expression of p, x, t, r)', comb: 'vec3 expression of p, n: which way it lies',
       lay: 0 stands up .. 1 lies flat, clump: metres between tufts, clumpK: how tightly they gather, curl, droop, width, spec, dens }) */
  K.fur = function (part, o) {
    o = Object.assign({ n: 120000, len: .03, lay: .45, clump: .0098, clumpK: .5, curl: .42, droop: .25, width: .00058, spec: .75, rough: .36, color: 'vec3(.80,.77,.72)', comb: 'vec3(0.,-1.,0.)', seed: 7 }, o || {});
    const M = part.mesh, rnd = U.rng(o.seed * 7919 + 13), nt = M.index.length / 3, cum = new Float64Array(nt), lenF = typeof o.len === 'function' ? o.len : () => o.len, vl = new Float32Array(M.n), g = new Float32Array(M.n * 2);
    let mxL = 0; for (let i = 0; i < M.n; i++) { vl[i] = Math.max(0, lenF([M.pos[i * 3], M.pos[i * 3 + 1], M.pos[i * 3 + 2]], [M.ext[i * 4], M.ext[i * 4 + 1], M.ext[i * 4 + 2]], [M.nor[i * 4], M.nor[i * 4 + 1], M.nor[i * 4 + 2]]) || 0); if (vl[i] > mxL) mxL = vl[i]; g[i * 2] = vl[i] * (1 - .55 * o.lay); }
    if (!mxL) throw new Error('fur on "' + part.name + '": len is 0 everywhere');
    let acc = 0; for (let t = 0; t < nt; t++) { const [a, b, c] = [M.index[t * 3], M.index[t * 3 + 1], M.index[t * 3 + 2]], p = i => [M.pos[i * 3], M.pos[i * 3 + 1], M.pos[i * 3 + 2]], A = p(a), l = (vl[a] + vl[b] + vl[c]) / 3; if (l > .02 * mxL) acc += U.len(U.cross(U.sub(p(b), A), U.sub(p(c), A))) * Math.min(1, .35 + .65 * l / mxL); cum[t] = acc; }
    // roots
    const n = Math.round(o.n), P = new Float32Array(n * 3), N = new Float32Array(n * 3), X = new Float32Array(n), L = new Float32Array(n);
    for (let i = 0; i < n; i++) { const r = rnd() * acc; let lo = 0, hi = nt - 1; while (lo < hi) { const m = (lo + hi) >> 1; if (cum[m] < r) lo = m + 1; else hi = m; } let u = rnd(), v = rnd(); if (u + v > 1) { u = 1 - u; v = 1 - v; } const w = [1 - u - v, u, v], id = [0, 1, 2].map(k => M.index[lo * 3 + k]); let nn = [0, 0, 0], l = 0; for (let k = 0; k < 3; k++) { for (let c = 0; c < 3; c++) { P[i * 3 + c] += M.pos[id[k] * 3 + c] * w[k]; nn[c] += M.nor[id[k] * 4 + c] * w[k]; } X[i] += M.ext[id[k] * 4] * w[k]; l += vl[id[k]] * w[k]; } nn = U.norm(nn); N.set(nn, i * 3); L[i] = l * (.62 + .42 * Math.pow(rnd(), .8)); }
    // tufts: one leader per little cell, every strand leans to the nearest leader that faces the same way
    const cs = o.clump, cell = new Map(), key = (a, b, c) => a + ',' + b + ',' + c; for (let i = 0; i < n; i++) { const k = key(Math.floor(P[i * 3] / cs), Math.floor(P[i * 3 + 1] / cs), Math.floor(P[i * 3 + 2] / cs)); if (!cell.has(k)) cell.set(k, i); }
    const a0 = new Float32Array(n * 4), a1 = new Float32Array(n * 4), a2 = new Float32Array(n * 4), a3 = new Float32Array(n * 4);
    for (let i = 0; i < n; i++) {
      const c = [0, 1, 2].map(q => Math.floor(P[i * 3 + q] / cs)); let b = i, bd = 1e9; for (let x = -1; x <= 1; x++) for (let y = -1; y <= 1; y++) for (let z = -1; z <= 1; z++) { const j = cell.get(key(c[0] + x, c[1] + y, c[2] + z)); if (j === undefined) continue; const d = (P[i * 3] - P[j * 3]) ** 2 + (P[i * 3 + 1] - P[j * 3 + 1]) ** 2 + (P[i * 3 + 2] - P[j * 3 + 2]) ** 2; if (d < bd && N[i * 3] * N[j * 3] + N[i * 3 + 1] * N[j * 3 + 1] + N[i * 3 + 2] * N[j * 3 + 2] > .3) { bd = d; b = j; } }
      a0.set([P[i * 3], P[i * 3 + 1], P[i * 3 + 2], rnd()], i * 4); a1.set([N[i * 3], N[i * 3 + 1], N[i * 3 + 2], L[i]], i * 4); a2.set([P[b * 3], P[b * 3 + 1], P[b * 3 + 2], U.fract(b * .618034)], i * 4); a3.set([N[b * 3], N[b * 3 + 1], N[b * 3 + 2], X[i]], i * 4);
    }
    { // the bare part casts the shadow of its fluffy volume
      const gl = G.gl; gl.bindBuffer(gl.ARRAY_BUFFER, part.geo.bufs.aUV); gl.bufferData(gl.ARRAY_BUFFER, g, gl.STATIC_DRAW); part.U.grow = .5; }
    const SEG = 7, w0 = o.width, it = F.item({
      name: part.name + ':fur', cast: '', vis: part.vis, geo: G.geo({ attrs: { aI0: [a0, 4, 1], aI1: [a1, 4, 1], aI2: [a2, 4, 1], aI3: [a3, 4, 1] }, count: SEG * 2 + 2, inst: n, mode: G.gl.TRIANGLE_STRIP }), U: part.U,
      vs: `#include <vert>
${K.placeGLSL(part.o)}
in vec4 aI0,aI1,aI2,aI3;uniform vec3 furSway;uniform float furLod;out vec3 vP,vT,vN;out vec4 vS;out vec3 vO;
vec3 comb(vec3 p,vec3 n){vec3 c=${o.comb};c-=n*dot(n,c);return c/max(length(c),.05);}
vec3 grow_(vec3 q0,vec3 n,float seed,float L,float t){float s=${num(1 / cs)};vec3 q=q0*s*.42;vec3 w=n3l(q,0.).xyz*.85+n3l(q*2.7+3.,0.).yzx*.60;
  vec3 d=normalize(n*${num(1 - o.lay * .86)}+comb(q0,n)*${num(o.lay * 1.25)}+w*${num(.75 * (1 - .55 * o.lay))});vec3 c=n3l(vec3(q.xy*3.1+seed*2.7,t*2.6+q.z+seed*5.),0.).xyz;
  return q0+d*L*t+comb(q0,n)*L*${num(.35 * o.lay + .12)}*t*t+(c+w.zxy)*L*${num(o.curl)}*t*t-n*L*${num(.22 * o.lay)}*t*t;}
void main(){int id=gl_VertexID;float sd=float(id&1)*2.-1.,t=float(id>>1)/${SEG}.;vec3 p=aI0.xyz,n=normalize(aI1.xyz),c=aI2.xyz,cn=normalize(aI3.xyz);mat4 A=poseM(p);mat3 A3=mat3(A);vec3 root=(A*vec4(deform(p),1.)).xyz,wn=normalize(A3*n);
if(dot(wn,toEye(root))<-.45||aI1.w<1e-4){vP=vT=vN=vO=vec3(0.,1.,0.);vS=vec4(0.);gl_Position=vec4(0.,0.,-9.,1.);return;}
float L=aI1.w,r=aI0.w,ck=${num(o.clumpK * .7)}+${num(o.clumpK * .7)}*fract(aI2.w*7.13);vec3 j=h13(r*917.+p.y*31.)-.5,P3[3];
for(int k=0;k<3;k++){float u=clamp(t+(float(k)-1.)*.14,0.,1.);vec3 a=grow_(p,n,r,L,u),b=grow_(c,cn,0.,L*1.03,u);vec3 q=mix(a,b,ck*smoothstep(.10,1.,u))+j*L*.30*u*u;P3[k]=root+A3*(q-p)+vec3(0.,-${num(o.droop)}*L*u*u,0.)+furSway*u*u;}
vec3 T=normalize(P3[2]-P3[0]);vec3 P=ribbon(P3[1],T,${num(w0)}*(1.-.72*t*t)*furLod,sd);vP=P;vT=T;vN=normalize(mix(wn,A3*cn,.4));vS=vec4(t,r,aI2.w,aI3.w);vO=p;gl_Position=uVP*vec4(P,1.);}`,
      fs: `#include <hairFrag>
#include <shapes>
${K.decl(part.o.uniforms)}${part.o.glsl || ''}
in vec3 vP,vT,vN,vO;in vec4 vS;out vec4 o;
vec3 furCol(vec3 p,float x,float t,float r){return ${o.color};}
void main(){vec3 V=normalize(uEye.xyz-vP),T=normalize(vT),N=normalize(vN);vec3 a=furCol(vO,vS.w,vS.x,vS.y)*(.90+.18*vS.y);a=mix(a*vec3(.88,.84,.80),a,smoothstep(0.,.6,vS.x));moonK=mix(1.,.14,smoothstep(.26,.66,dot(N,V)));
if(dot(N,V)<0.)N=normalize(N-V*dot(N,V)*1.1);float ao=mix(${num(.42 - .1 * (1 - o.lay))},1.,smoothstep(0.,.75,vS.x));o=vec4(hairShade(a,vP,T,N,V,${num(o.rough)},ao,${num(o.dens || Math.min(60, .7 / Math.max(mxL, .012)))},${num(o.spec)}),1.);}`
    });
    part.U.furSway = part.U.furSway || [0, 0, 0]; part.U.furLod = 1; it.lodC = {};
    it.inst = sh => { const k = (K.orbit ? 'o' : '') + sh; let l = it.lodC[k]; if (!l) { const b = part.bs(); l = it.lodC[k] = K.lod(sh, [b[0], b[1], b[2]], w0); } part.U.furLod = l[1]; return Math.floor(n * l[0]); };
    it.sway = v => { part.U.furSway = v; }; part.fur = it; return it;
  };

  /* K.locks(name, list, { color:[r,g,b], width, frame: P => frame, bend: (worldPoint, k 0..1, lock, P) => worldPoint })
     lock = { p: 8 points from root to tip (rest space of that frame), n: outward normal, r: 8 radii or one number, flat: .5-.9, cnt: strands, cov: how much is hidden under the next lock } */
  const PROF = [.46, .80, 1, 1.05, 1.0, .84, .58, .20];
  K.curve8 = pts => Array.from({ length: 8 }, (_, i) => U.crv(pts, i / 7)); // any number of points -> the 8 a lock needs
  K.locks = function (name, Lk, o) {
    o = Object.assign({ color: [.755, .730, .690], width: .00054, dens: 46, rough: .30, spec: 1, seed: 3 }, o || {}); const rnd = U.rng(o.seed * 104729), rr = (a, b) => a + (b - a) * rnd(), n = Lk.length, tex = G.tex(9, n, { f: 'rgba32f', linear: false }), dat = new Float32Array(9 * n * 4), list = [];
    Lk.forEach((l, i) => {
      if (l.p.length !== 8) l.p = K.curve8(l.p); if (!Array.isArray(l.r)) l.r = PROF.map(v => v * l.r); const cl = []; for (let c = 0; c < 9; c++) { const a = c * 2.4 + rnd() * .7, r = Math.sqrt((c + .4) / 9); cl.push([Math.cos(a) * r * .92, Math.sin(a) * r * .92]); }
      for (let k = 0; k < (l.cnt || 400); k++) { const fly = rnd() < .035, a = rnd() * TAU, r = Math.sqrt(U.lerp(.10, 1, rnd())) * (fly ? rr(1.05, 1.45) : 1), ox = Math.cos(a) * r, oy = Math.sin(a) * r; let bi = 0, bd = 9; cl.forEach((q, j) => { const d = (q[0] - ox) ** 2 + (q[1] - oy) ** 2; if (d < bd) { bd = d; bi = j; } }); list.push([i, ox, oy, rnd(), 1 - .30 * Math.pow(rnd(), 1.7), rnd(), fly ? rr(1.6, 3) : rr(.4, 1), rr(-1, 1), cl[bi][0], cl[bi][1], l.cov === undefined ? .4 : l.cov, l.shade === undefined ? 1 : l.shade]); }
    });
    for (let i = list.length - 1; i > 0; i--) { const j = Math.floor(rnd() * (i + 1)), t = list[i]; list[i] = list[j]; list[j] = t; }
    const N = list.length, A = [0, 1, 2].map(() => new Float32Array(N * 4)); list.forEach((s, i) => A.forEach((a, k) => a.set(s.slice(k * 4, k * 4 + 4), i * 4)));
    const geo = seg => G.geo({ attrs: { aI0: [A[0], 4, 1], aI1: [A[1], 4, 1], aI2: [A[2], 4, 1] }, count: seg * 2 + 2, inst: N, mode: G.gl.TRIANGLE_STRIP }); let ball = [0, 0, 0, 1];
    const it = F.item({
      name, vis: o.vis, geo: geo(16), sgeo: geo(8), U: { tG: tex, lod: 1, hairAlb: o.color }, bs: () => ball,
      vs: `#include <vert>
in vec4 aI0,aI1,aI2;uniform sampler2D tG;uniform float lod;out vec3 vP,vT,vN;out vec4 vS;
vec4 gp(int i,int r){return texelFetch(tG,ivec2(clamp(i,0,7),r),0);}
void main(){int id=gl_VertexID,r=int(aI0.x+.5);float sd=float(id&1)*2.-1.;
#ifdef SHADOW
float t=float(id>>1)/8.;float wk=lod*2.6;
#else
float t=float(id>>1)/16.;float wk=lod;
#endif
float r2_=fract(aI1.y*37.13),tl=mix(.17*r2_*smoothstep(.6,.1,aI2.z),aI1.x,t),s=tl*7.;int i=min(int(s),6);float f=s-float(i);
vec4 a=gp(i-1,r),b=gp(i,r),c=gp(i+1,r),d=gp(i+2,r);if(i==0)a=2.*b-c;if(i==6)d=2.*c-b;vec4 nn=texelFetch(tG,ivec2(8,r),0);
float f2=f*f,f3=f2*f;vec3 p=.5*(2.*b.xyz+(c.xyz-a.xyz)*f+(2.*a.xyz-5.*b.xyz+4.*c.xyz-d.xyz)*f2+(3.*b.xyz-a.xyz-3.*c.xyz+d.xyz)*f3);
vec3 T=normalize(.5*((c.xyz-a.xyz)+2.*(2.*a.xyz-5.*b.xyz+4.*c.xyz-d.xyz)*f+3.*(3.*b.xyz-a.xyz-3.*c.xyz+d.xyz)*f2)+1e-6);
vec3 Bn=normalize(cross(nn.xyz,T)),N=cross(T,Bn);float rad=mix(b.w,c.w,f);
vec2 o=mix(aI0.yz,aI2.xy+(aI0.yz-aI2.xy)*(.46+.34*fract(aI2.x*9.7+aI0.x*.37)),smoothstep(.12,.90,tl));
float tw=(aI0.x*7.31-floor(aI0.x*7.31)-.5)*1.6*tl;o=mat2(cos(tw),-sin(tw),sin(tw),cos(tw))*o;
vec3 q=vec3(aI0.w*31.+aI0.x*3.7,tl*2.6,aI1.y*17.);vec3 w=n3l(q,0.).xyz*.60+n3l(q*vec3(1.,2.6,1.)+4.,0.).yzx*.30;
vec3 q2=vec3(aI2.xy*3.1+aI0.x*1.9,tl*3.3);vec3 wc=n3l(q2,0.).xyz*.45;
vec3 off=Bn*(o.x+(w.x*aI1.z*.42+wc.x)*smoothstep(0.,.4,tl))+N*(o.y+(w.y*aI1.z*.42+wc.y)*smoothstep(0.,.4,tl))*nn.w;vec3 P=p+off*rad;
vec3 T2=normalize(T+(Bn*(w.z*.16*aI1.z+wc.z*.22)+N*(w.x*.10*aI1.z))*smoothstep(0.,.3,tl));
P=ribbon(P,T2,${num(o.width)}*(.70+.6*aI0.w)*mix(1.,.30,tl*tl)*wk,sd);vP=P;vT=T2;vN=normalize(N*(.62+.75*o.y)+Bn*o.x*.95);
float deep=smoothstep(-.9,.75,o.y-.55*o.x*o.x);float cover=mix(1.,mix(.30,1.,smoothstep(.10,.62,tl)),aI2.z);
vS=vec4(tl,aI1.w,mix(.34,1.,deep)*cover*mix(.72,1.,smoothstep(0.,.12,tl)),aI2.w);gl_Position=uVP*vec4(P,1.);}`,
      fs: `#include <hairFrag>
in vec3 vP,vT,vN;in vec4 vS;uniform vec3 hairAlb;out vec4 o;
void main(){vec3 V=normalize(uEye.xyz-vP);vec3 a=hairAlb*vS.w*(1.+.07*vS.y);a=mix(a,a*vec3(.93,.90,.86),smoothstep(.35,0.,vS.x)*.6);
vec3 T=normalize(vT),N=normalize(vN);if(dot(N,V)<0.)N=normalize(N-V*dot(N,V)*1.2);o=vec4(hairShade(a,vP,T,N,V,${num(o.rough)}+.05*vS.y,vS.z,${num(o.dens)},${num(o.spec)}),1.);}`
    });
    const lc = {}; it.inst = (sh, sdw) => { const k = (K.orbit ? 'o' : '') + sh, l = lc[k] || (lc[k] = K.lod(sh, ball, o.width)); it.U.lod = l[1]; return Math.floor(N * l[0] * (sdw ? .22 : 1)); };
    K.update((P, S) => {
      const f = o.frame ? o.frame(P, S) : U.I(), mn = [1e9, 1e9, 1e9], mx = [-1e9, -1e9, -1e9];
      Lk.forEach((l, i) => { for (let k = 0; k < 8; k++) { let w = U.pt(f, l.p[k]); if (o.bend) w = o.bend(w, k / 7, l, P, l.p[k]); const q = (i * 9 + k) * 4; for (let c = 0; c < 3; c++) { dat[q + c] = w[c]; mn[c] = Math.min(mn[c], w[c]); mx[c] = Math.max(mx[c], w[c]); } dat[q + 3] = l.r[k]; } const nn = U.dir(f, U.norm(l.n)), q = (i * 9 + 8) * 4; dat[q] = nn[0]; dat[q + 1] = nn[1]; dat[q + 2] = nn[2]; dat[q + 3] = l.flat || .7; });
      G.upd(tex, dat); ball = [...U.lerp3(mn, mx, .5), U.len(U.sub(mx, mn)) / 2 + .04];
    });
    return it;
  };
})();

``````

</details>

<details>
<summary>kit/engine/util.js</summary>

``````js
'use strict';
/* Small maths kit: vectors as [x,y,z], frames, splines, easing, seeded random. */
(function () {
  const U = window.U = {};
  U.add = (a, b) => [a[0] + b[0], a[1] + b[1], a[2] + b[2]];
  U.sub = (a, b) => [a[0] - b[0], a[1] - b[1], a[2] - b[2]];
  U.mul = (a, s) => [a[0] * s, a[1] * s, a[2] * s];
  U.mad = (a, b, s) => [a[0] + b[0] * s, a[1] + b[1] * s, a[2] + b[2] * s];
  U.dot = (a, b) => a[0] * b[0] + a[1] * b[1] + a[2] * b[2];
  U.cross = (a, b) => [a[1] * b[2] - a[2] * b[1], a[2] * b[0] - a[0] * b[2], a[0] * b[1] - a[1] * b[0]];
  U.len = a => Math.hypot(a[0], a[1], a[2]);
  U.norm = a => { const l = Math.hypot(a[0], a[1], a[2]) || 1; return [a[0] / l, a[1] / l, a[2] / l]; };
  U.lerp3 = (a, b, t) => [a[0] + (b[0] - a[0]) * t, a[1] + (b[1] - a[1]) * t, a[2] + (b[2] - a[2]) * t];
  U.lerp = (a, b, t) => a + (b - a) * t;
  U.clamp = (x, a, b) => x < a ? a : x > b ? b : x;
  U.ss = (a, b, x) => { const t = U.clamp((x - a) / (b - a), 0, 1); return t * t * (3 - 2 * t); };
  U.sss = (a, b, x) => { const t = U.clamp((x - a) / (b - a), 0, 1); return t * t * t * (t * (t * 6 - 15) + 10); };
  U.gauss = (x, w) => Math.exp(-x * x / (w * w));
  U.fract = x => x - Math.floor(x);
  U.mod = (a, b) => a - b * Math.floor(a / b);
  U.D = Math.PI / 180;
  U.rng = seed => { let a = seed >>> 0; return () => { a = (a + 0x6D2B79F5) | 0; let t = Math.imul(a ^ (a >>> 15), 1 | a); t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296; }; };
  // frames: {o:[..], x:[..], y:[..], z:[..]} columns of a rigid transform
  const F = (o, x, y, z) => ({ o, x, y, z }); U.frame = F;
  U.I = () => F([0, 0, 0], [1, 0, 0], [0, 1, 0], [0, 0, 1]);
  U.dir = (f, v) => [f.x[0] * v[0] + f.y[0] * v[1] + f.z[0] * v[2], f.x[1] * v[0] + f.y[1] * v[1] + f.z[1] * v[2], f.x[2] * v[0] + f.y[2] * v[1] + f.z[2] * v[2]];
  U.pt = (f, v) => U.add(f.o, U.dir(f, v));
  U.unpt = (f, p) => { const d = U.sub(p, f.o); return [U.dot(d, f.x), U.dot(d, f.y), U.dot(d, f.z)]; };
  U.undir = (f, d) => [U.dot(d, f.x), U.dot(d, f.y), U.dot(d, f.z)];
  U.compose = (a, b) => F(U.pt(a, b.o), U.dir(a, b.x), U.dir(a, b.y), U.dir(a, b.z));
  U.rotX = a => { const c = Math.cos(a), s = Math.sin(a); return F([0, 0, 0], [1, 0, 0], [0, c, s], [0, -s, c]); };
  U.rotY = a => { const c = Math.cos(a), s = Math.sin(a); return F([0, 0, 0], [c, 0, -s], [0, 1, 0], [s, 0, c]); };
  U.rotZ = a => { const c = Math.cos(a), s = Math.sin(a); return F([0, 0, 0], [c, s, 0], [-s, c, 0], [0, 0, 1]); };
  U.at = (o, f) => F(o, f.x, f.y, f.z);
  U.chain = (...fs) => fs.reduce(U.compose);
  U.euler = (yaw, pitch, roll) => U.chain(U.rotY(yaw), U.rotX(pitch), U.rotZ(roll)); // radians; +pitch tips forward (+z down)
  U.inv = f => { const x = [f.x[0], f.y[0], f.z[0]], y = [f.x[1], f.y[1], f.z[1]], z = [f.x[2], f.y[2], f.z[2]]; const r = F([0, 0, 0], x, y, z); const o = U.dir(r, f.o); r.o = [-o[0], -o[1], -o[2]]; return r; };
  U.m4 = (f, s) => { s = s || 1; return new Float32Array([f.x[0] * s, f.x[1] * s, f.x[2] * s, 0, f.y[0] * s, f.y[1] * s, f.y[2] * s, 0, f.z[0] * s, f.z[1] * s, f.z[2] * s, 0, f.o[0], f.o[1], f.o[2], 1]); };
  U.aim = (o, zdir, up) => { const z = U.norm(zdir), x = U.norm(U.cross(up, z)); return F(o, x, U.cross(z, x), z); };
  U.nlerp = (a, b, t) => { // blend two frames
    const o = U.lerp3(a.o, b.o, t), z = U.norm(U.lerp3(a.z, b.z, t)), y0 = U.lerp3(a.y, b.y, t), x = U.norm(U.cross(y0, z)); return F(o, x, U.cross(z, x), z); };
  // monotone-ish cubic through (x_i, y_i); optional period
  U.curve = function (keys, period) {
    const X = keys.map(k => k[0]), Y = keys.map(k => k[1]), n = X.length, S = [];
    for (let i = 0; i < n; i++) {
      let x0, y0, x1, y1;
      if (period) { const a = (i - 1 + n) % n, b = (i + 1) % n; x0 = X[a] - (i === 0 ? period : 0); y0 = Y[a]; x1 = X[b] + (i === n - 1 ? period : 0); y1 = Y[b]; }
      else { x0 = X[Math.max(i - 1, 0)]; y0 = Y[Math.max(i - 1, 0)]; x1 = X[Math.min(i + 1, n - 1)]; y1 = Y[Math.min(i + 1, n - 1)]; }
      if (keys[i][2] !== undefined) S.push(keys[i][2]);
      else { const hl = X[i] - x0, hr = x1 - X[i]; if (!hl || !hr) { S.push(0); continue; } const dl = (Y[i] - y0) / hl, dr = (y1 - Y[i]) / hr; S.push(dl * dr <= 0 && !period ? 0 : (dl * hr + dr * hl) / (hl + hr)); }
    }
    return x => {
      let i, x0, x1, j;
      if (period) { x = X[0] + U.mod(x - X[0], period); i = n - 1; while (i > 0 && X[i] > x) i--; j = (i + 1) % n; x0 = X[i]; x1 = i === n - 1 ? X[0] + period : X[j]; }
      else { if (x <= X[0]) return Y[0]; if (x >= X[n - 1]) return Y[n - 1]; i = n - 1; while (i > 0 && X[i] > x) i--; j = i + 1; x0 = X[i]; x1 = X[j]; }
      const h = x1 - x0, t = (x - x0) / h, t2 = t * t, t3 = t2 * t;
      return Y[i] * (2 * t3 - 3 * t2 + 1) + S[i] * h * (t3 - 2 * t2 + t) + Y[j] * (3 * t2 - 2 * t3) + S[j] * h * (t3 - t2);
    };
  };
  // smooth closed / open point splines (Catmull-Rom), u in 0..1
  U.crv = function (P, u, closed) {
    const n = P.length, m = closed ? n : n - 1; let s = closed ? U.mod(u, 1) * m : U.clamp(u, 0, 1) * m, i = Math.min(Math.floor(s), m - 1), t = s - i;
    const g = k => closed ? P[(k + n) % n] : (k < 0 ? U.sub(U.mul(P[0], 2), P[1]) : k >= n ? U.sub(U.mul(P[n - 1], 2), P[n - 2]) : P[k]);
    const a = g(i - 1), b = g(i), c = g(i + 1), d = g(i + 2), r = [0, 0, 0], t2 = t * t, t3 = t2 * t;
    for (let k = 0; k < 3; k++) r[k] = .5 * (2 * b[k] + (c[k] - a[k]) * t + (2 * a[k] - 5 * b[k] + 4 * c[k] - d[k]) * t2 + (3 * b[k] - a[k] - 3 * c[k] + d[k]) * t3);
    return r;
  };
  // regular grid of (u,v): shared by every parametric surface
  U.grid = function (nu, nv) {
    const uv = new Float32Array((nu + 1) * (nv + 1) * 2), ix = new Uint32Array(nu * nv * 6); let k = 0;
    for (let j = 0; j <= nv; j++) for (let i = 0; i <= nu; i++) { uv[k++] = i / nu; uv[k++] = j / nv; }
    k = 0; for (let j = 0; j < nv; j++) for (let i = 0; i < nu; i++) { const a = j * (nu + 1) + i, b = a + 1, c = a + nu + 1, d = c + 1; ix[k++] = a; ix[k++] = b; ix[k++] = c; ix[k++] = b; ix[k++] = d; ix[k++] = c; }
    return { uv, ix };
  };
  U.halton = (i, b) => { let f = 1, r = 0; while (i > 0) { f /= b; r += f * (i % b); i = Math.floor(i / b); } return r; };
  // value noise in 1D for organic motion, smooth and deterministic
  U.n1 = (x, s) => { const h = i => { let n = Math.imul((i | 0) + ((s || 0) * 131 | 0), 1597334677) ^ 0x5bd1e995; n = Math.imul(n ^ (n >>> 15), 2246822519); n ^= n >>> 13; return (n >>> 0) / 4294967296 * 2 - 1; }; const i = Math.floor(x), f = x - i, w = f * f * f * (f * (f * 6 - 15) + 10); return h(i) * (1 - w) + h(i + 1) * w; };
})();

``````

</details>

<details>
<summary>kit/engine/world.js</summary>

``````js
'use strict';
/* The world: ground that takes footprints, snowy or bare pines, things that fall, dust, breath, glitter. */
(function () {
  const G = window.G, U = window.U, F = window.F, K = window.KIT, C = G.chunks, D = U.D, TAU = Math.PI * 2, W = window.WORLD = {};
  const hash = (a, b) => { let n = Math.imul((a | 0) + 17, 374761393) ^ Math.imul((b | 0) + 91, 668265263); n = Math.imul(n ^ (n >>> 13), 1274126177); return ((n ^ (n >>> 16)) >>> 0) / 4294967296; };

  // ---------------------------------------------------------------- ground
  /* K.ground({ kind, prints: t => walk.prints(t), depth, path, rough, mat, col, col2 }). The surface lies at y = depth where the hero walks, soles press down to y = 0.
     col = colour, col2 = colour where it was pressed. path = half width of the flat lane along x = 0; beyond it the ground rolls by hills metres. */
  const KIND = { // colour, pressed, soft light wrap, [mottling, glitter, gloss, sky mirror], depth, rim, fine bumps, relief
    snow: [[.90, .925, .955], [.80, .845, .90], [.16, .20, .27], [.05, 1, .30, 0], .06, 1, 1, 1], sand: [[.62, .44, .27], [.50, .345, .205], [.06, .05, .04], [.10, .10, .55, 0], .022, .7, 1.1, .7],
    dirt: [[.125, .083, .053], [.075, .050, .033], [.03, .02, .02], [.28, 0, .60, 0], .014, .5, 2.0, .8], moss: [[.050, .078, .022], [.035, .050, .017], [.08, .10, .04], [.40, 0, .7, 0], .012, .2, 2.4, .9],
    floor: [[.10, .10, .115], [.10, .10, .115], [0, 0, 0], [.04, 0, .16, 1], 0, 0, .05, 0], paper: [[.55, .53, .50], [.55, .53, .50], [.05, .05, .05], [.02, 0, .8, 0], 0, 0, .15, 0]
  };
  K.ground = function (o) {
    const q = KIND[o.kind || 'snow']; if (!q) throw new Error('ground kinds: ' + Object.keys(KIND).join(', ')); o = Object.assign({ col: q[0], col2: q[1], depth: q[4], path: .55, hills: .9 * q[7], relief: q[7], mat: '', glsl: '', tread: 1 }, o);
    const R = 2048, NP = 32, gl = G.gl, X = { framers: K.framers }; W.depth = o.depth; K.groundCol = U.mul(o.col, .97); K.groundY0 = Math.max(0, o.depth - .05); const f = K.num;
    C.sole = o.sole || `
// outline of the sole, metres for a foot .30 long, y runs heel to toe, s = +1 left / -1 right
float soleD(vec2 p,float s){p.x*=s;float a=length(p-vec2(0.,-.060))-.0465;float b=length((p-vec2(.004,.146))*vec2(1.,.90))-.0655;
float c=length(vec2(p.x-.002,max(abs(p.y-.045)-.09,0.)))-.041;return smin(smin(a,b,.05),c,.045);}
`;
    C.ground = o.height ? `float groundBase(vec2 p){${o.height}}\n` : `
float groundBase(vec2 p){
  float ax=abs(p.x)/${f(o.path)},side=smoothstep(1.,6.2,ax);vec3 q=vec3(p.x,0.,p.y);
  float h=${f(o.depth)}+${f(o.hills)}*(side*(.18+.21*n3l(q*.30+3.,0.).x+.095*n3l(q*.75,0.).y)+smoothstep(3.,16.,abs(p.x)));
  float rl=${f(o.relief)};h+=rl*smoothstep(.36,1.36,ax)*(.030*n3l(q*1.6+9.,0.).z+.012*n3l(q*4.1+2.,0.).x);
  float cl=smoothstep(-.25,.55,n3l(q*2.3+6.,0.).w);
  h+=rl*(.0070*n3l(q*5.3,0.).w+(.0024+.0030*cl)*n3l(q*14.,0.).y+(.0010+.0020*cl)*n3l(q*37.,0.).z+.0011*cl*max(n3l(q*88.,0.).x,0.));
  return h;}
`;
    C.groundTex = `
uniform sampler2D tH,tHN;uniform vec4 reg;
vec2 regUV(vec2 p){return (p-reg.xy)/(2.*reg.z)+.5;}
float regIn(vec2 p){vec2 a=abs(p-reg.xy)/reg.z;return smoothstep(.99,.93,max(a.x,a.y));}
float hAt(vec2 p){return textureLod(tH,regUV(p),0.).r;}
`;
    // heights for planting things: K.heights([[x,z],...]) -> [y,...]
    const pp = G.prog('ground:probe', G.FS, `#include <sdf>\n#include <noiseV>\n${C.ground}\nuniform sampler2D tP;out vec4 o;void main(){o=vec4(groundBase(texelFetch(tP,ivec2(gl_FragCoord.xy),0).xy),0.,0.,1.);}`);
    K.heights = L => { const n = L.length, w = 256, h = Math.ceil(n / w), d = new Float32Array(w * h * 4); L.forEach((p, i) => { d[i * 4] = p[0]; d[i * 4 + 1] = p[1]; }); const tP = G.tex(w, h, { f: 'rgba32f', data: d, linear: false }), T = G.tex(w, h, { f: 'rgba32f', linear: false }), B = G.fbo([T]); G.bind(B); gl.disable(gl.DEPTH_TEST); gl.disable(gl.BLEND); G.full(pp, { tP }); const r = G.read(B, 0, w, h); gl.bindFramebuffer(gl.FRAMEBUFFER, null); gl.deleteFramebuffer(B.id); gl.deleteTexture(tP.id); gl.deleteTexture(T.id); return L.map((_, i) => r[i * 4]); };
    const tH = G.tex(R, R, { f: 'rgba32f' }), tHN = G.tex(R, R, {}), fH = G.fbo([tH]), fN = G.fbo([tHN]); G.globals.tH = tH; G.globals.tHN = tHN; G.globals.reg = [0, 0, 1, R];
    const GU = { sp: [1, 90], ga: o.col, gb: o.col2, gw: q[2], gp: [q[3][0], o.glitter === undefined ? q[3][1] : o.glitter, o.gloss || q[3][2], q[3][3]], gb2: q[6] };
    const pH = G.prog('snow:height', G.FS, `#include <sdf>
#include <noiseV>
${C.sole}
${C.ground}
uniform vec4 reg;uniform vec4 pr[${NP}];uniform vec4 ps[${NP}];uniform float sc[${NP}];uniform vec4 pk;uniform int np;out vec4 o;
void main(){
  vec2 p=reg.xy+(gl_FragCoord.xy/${R}.*2.-1.)*reg.z;float h0=groundBase(p),h=h0,m=0.,lift=0.;
  float w1=n3l(vec3(p*24.,1.5),0.).x,w2=n3l(vec3(p*70.,4.5),0.).y,w3=n3l(vec3(p*150.,8.5),0.).z;
  for(int i=0;i<np;i++){
    float k=sc[i];vec2 q=(p-pr[i].xy)/k;if(abs(q.y)>.6||abs(q.x)>.34)continue;
    float c=cos(pr[i].z),s=sin(pr[i].z);q=vec2(c*q.x-s*q.y,s*q.x+c*q.y);
    float d=soleD(q,pr[i].w)+.0042*w1+.0020*w2;
    float fl=max(0.,ps[i].x/k+ps[i].y*(q.y+.085));float h1=(h0-pk.x)/k+pk.x/k;float deep=sat((h1-fl)/.05*min(1.,.05*k/max(pk.x,.002)));
    float tr=0.;{ // tread: chevron lugs, a heel block, a smooth waist
      float v=abs(q.x*pr[i].w-.002);float ch=smoothstep(-.35,.35,sin((q.y+v*.55)*230.))*smoothstep(-.004,-.012,d);float zone=smoothstep(.045,.06,q.y)+smoothstep(-.012,-.022,q.y);
      tr=.0055*ch*sat(zone)*deep;}
    float wall=smoothstep(.0095,-.0045,d);
    h=mix(h,min(h,(fl+tr*pk.z+.0012*w3)*k),wall);m=max(m,wall*deep);
    float od=max(d,0.);
    lift=max(lift,k*pk.y*deep*(.0125*g1(od-.017,.015)*(.75+.8*w1)+.0075*exp(-od/.05)*smoothstep(.10,.55,w2)+.0045*exp(-od/.09)*smoothstep(.22,.6,w3))*smoothstep(-.004,.006,d));
    float tp=ps[i].z;if(tp>0.){ // toe drags out over the front edge
      vec2 r=q-vec2(.003*pr[i].w,.185);float k=clamp(r.y/.13,0.,1.);float rd=length(r-vec2(0.,.13*k))-mix(.050,.012,k)+.005*w1+.002*w2;float fy=.010+max(r.y,0.)*.36+.002*w2;
      float wl=smoothstep(.012,-.006,rd)*smoothstep(0.,.35,tp-k*.6);h=mix(h,min(h,fy*k),wl);m=max(m,wl*.6);
      lift=max(lift,wl<.5?k*pk.y*tp*.008*g1(max(rd,0.)-.014,.014)*(.7+.9*w1)*step(0.,r.y+.02):0.);}
  }
  h+=lift*(1.-m);o=vec4(h,m,lift*60.,1.);
}`);
    const pN = G.prog('snow:normal', G.FS, `uniform sampler2D tH;uniform vec4 reg;out vec4 o;
void main(){ivec2 p=ivec2(gl_FragCoord.xy);float e=2.*reg.z/${R}.;vec4 c=texelFetch(tH,p,0);
#define T(x,y) texelFetch(tH,clamp(p+ivec2(x,y),ivec2(0),ivec2(${R - 1})),0).r
vec2 g=vec2(T(1,0)-T(-1,0),T(0,1)-T(0,-1))/(2.*e);
float a=0.;for(int i=0;i<10;i++){float t=float(i)*.62832+.3;vec2 d=vec2(cos(t),sin(t));float mx=0.;for(int k=1;k<=5;k++){float r=.0045*pow(1.9,float(k));ivec2 q=ivec2(round(d*r/e));if(q==ivec2(0))continue;float dh=T(q.x,q.y)-c.r;mx=max(mx,dh/length(vec2(q)*e));}a+=1.-mx/sqrt(1.+mx*mx);}
o=vec4(-g,a/10.,c.g);}`);
    // each shot has its own fixed patch of fine ground: it never moves while the camera runs
    const regs = {}; const reg4 = sh => { if (!regs[sh]) { const s = K.mv.shots[sh], m = K.mid(sh), h = s.ground || U.clamp(U.len(U.sub(m.center, m.eye)) * .95, .5, 8), v = U.lerp3(m.center, m.eye, .22); regs[sh] = [v[0], v[2], h, R]; } return regs[sh]; };
    X.framers.push((t, sh) => {
      const reg = reg4(sh); G.globals.reg = reg; GU.sp = [reg[2] * .62, 90];
      const list = (o.prints ? o.prints(t) : []).filter(p => Math.abs(p.z - reg[1]) < reg[2] + .5 && Math.abs(p.x - reg[0]) < reg[2] + .5 && p.tau >= 0).slice(0, NP), pr = new Float32Array(NP * 4), ps = new Float32Array(NP * 4), sc = new Float32Array(NP).fill(1);
      list.forEach((p, i) => { pr.set([p.x, p.z, p.yaw || 0, p.side || 1], i * 4); ps.set([p.heel || 0, p.slope || 0, p.toe || 0, i], i * 4); sc[i] = p.scale || 1; });
      gl.disable(gl.BLEND); gl.disable(gl.DEPTH_TEST); G.bind(fH); G.full(pH, { reg, pr, ps, sc, pk: [o.depth, q[5], o.tread, 0], np: list.length }); G.bind(fN); G.full(pN, { tH, reg });
    });
    const g = U.grid(760, 760);
    const item = W.groundItem = F.item({
      name: 'ground', cast: '', defs: ['WORLD'], U: GU, geo: G.geo({ attrs: { aUV: [g.uv, 2] }, index: g.ix }),
      vs: `#include <vert>
${C.ground}
#include <groundTex>
in vec2 aUV;uniform vec2 sp;out vec3 vP;
void main(){vec2 u=aUV*2.-1.;vec2 p=reg.xy+u*sp.x+u*u*u*u*u*sp.y;float k=regIn(p);float h=k>0.?hAt(p):0.;if(k<1.)h=mix(groundBase(p),h,k);vP=vec3(p.x,h,p.y);gl_Position=uVP*vec4(vP,1.);}`,
      fs: `#include <surfFrag>
#include <groundTex>
in vec3 vP;uniform vec3 ga,gb,gw;uniform float gb2;uniform vec4 gp;out vec4 o;
${o.glsl}
float hsh(vec3 P,vec3 L,float len){float j=fract(ign(gl_FragCoord.yx+7.)+uTim.y*.618);for(int i=0;i<10;i++){float s=len*pow((float(i)+j+.12)/10.,1.4);vec3 q=P+L*s;if(q.y-hAt(q.xz)<-.0012)return 0.;}return 1.;}
vec3 glint(vec3 P,vec3 N,vec3 HL,vec3 EL,vec3 HM,vec3 EM,float px){
  vec3 r=vec3(0.);float lv=max(log2(px*1.5/.0011),0.),l0=floor(lv),f=lv-l0;
  for(int k=0;k<2;k++){float c=.0030*exp2(l0+float(k));vec2 q=P.xz/c,id=floor(q);vec2 h=h22(id+l0*17.+float(k)*17.);vec2 d=fract(q)-.25-.5*h;
    vec3 a=h23(id*1.31+l0*5.+float(k)*5.+.7)*2.-1.;vec3 n=normalize(N+a*vec3(.85,.35,.85));float s=smoothstep(.24,.06,length(d));
    r+=(k==0?1.-f:f)*s*(EL*pow(max(dot(n,HL),0.),700.)+EM*pow(max(dot(n,HM),0.),420.)*.8);}
  return r;}
void main(){
  vec3 P=vP,V=normalize(uEye.xyz-P);float in_=regIn(P.xz);vec4 t=texture(tHN,regUV(P.xz));
  vec3 N=normalize(vec3(t.x,1.,t.y));float ao=t.z,ms=t.w;if(in_<1.){vec3 fN=normalize(cross(dFdy(P),dFdx(P)));if(fN.y<0.)fN=-fN;N=normalize(mix(fN,N,in_));ao=mix(1.,ao,in_);ms*=in_;}
  vec3 Ng=N;float dist=length(uEye.xyz-P),px=uCamR.w*dist;
  vec3 q=vec3(P.xz,P.y);float f1=smoothstep(1.4,.35,px*430.),f2=smoothstep(1.4,.35,px*130.),f3=smoothstep(1.4,.3,px*30.);
  vec3 b=(n3(q*430.).xyz*.20*f1+n3(q*130.+5.).xyz*.13*f2+n3(q*30.+9.).xyz*.085*f3)*gb2;
  N=normalize(N+vec3(b.x,0.,b.y)*mix(1.,.65,ms));
  vec3 alb=mix(ga,gb,ms)*(1.+gp.x*b.z+gp.x*n3(q*7.).x+gp.x*.7*n3(q*1.3).y);${o.mat}
  vec2 j=shJ();vec3 L,c=vec3(0.);vec3 wr=gw;
  vec3 E=lampE(P,L);float vis=lampTh(P,Ng,j)>.012?0.:1.;if(in_>.5&&vis>0.)vis*=hsh(P+Ng*.002,L,.20);
  vec3 HL=normalize(L+V),EL=E*vis;c+=EL*alb*wrapD(dot(N,L),wr)/PI;c+=E*(1.-vis)*alb*gw*.16*ao; // light that wandered inside the snow
  vec3 Lm=uMoonDir.xyz;float vm=moonTh(P,Ng,j.yx)>.012?0.:1.;if(in_>.5&&vm>0.)vm*=hsh(P+Ng*.002,Lm,.16);
  vec3 HM=normalize(Lm+V),EM=uMoonCol.rgb*vm;c+=EM*alb*wrapD(dot(N,Lm),wr)/PI;
  c+=uDomeCol.rgb*(domeTh(P,Ng,j)>.012?0.:1.)*alb*wrapD(dot(N,uDomeDir.xyz),wr)/PI*mix(ao,1.,.15);
  c+=alb*uAmbUp.rgb*.35*ao;
  float nv=max(dot(N,V),.03);Mat m=matDef();float fr=.03+.97*pow(1.-max(dot(V,HM),0.),5.);
  c+=(EL*dGGX(sat(dot(N,HL)),gp.z)*vSm(sat(dot(N,L)),nv,gp.z)*sat(dot(N,L))+EM*dGGX(sat(dot(N,HM)),gp.z)*vSm(sat(dot(N,Lm)),nv,gp.z)*sat(dot(N,Lm))*2.2)*fr;
  c+=glint(P,Ng,HL,EL,HM,EM,px)*mix(1.,.35,ms)*4.2*gp.y;c+=gp.w*skyRad(reflect(-V,N),gp.z)*(.04+.96*pow(1.-nv,5.))*ao;
  o=vec4(c,1.);
}`
    });
    return item;
  };

  // ---------------------------------------------------------------- pines
  const f3 = a => new Float32Array(a), spine = x => -.20 * x * x + .035 * x * x * x * x, f = K.num; let rnd = U.rng(4242); const rr = (a, b) => a + (b - a) * rnd();
  // one bough, length 1 along +x. attributes: position, normal, (kind 0 needle / 1 snow / 2 wood, frost, along, side)
  function bough(o) {
    const P = [], N = [], E = [], I = [];
    const twig = (a, d, L, n, frost) => {
      for (let i = 0; i < n; i++) {
        const t = (i + rnd() * .8) / n, c = U.mad(a, d, L * t); c[1] -= .10 * L * t * t; let r = U.norm([rr(-1, 1), rr(-.55, 1), rr(-1, 1)]); r = U.norm(U.sub(r, U.mul(d, U.dot(r, d))));
        const nd = U.norm(U.add(U.mul(d, rr(.55, .95)), r)), l = o.nl * rr(.75, 1.2) * (1 - .35 * t), w = o.nw * rr(.8, 1.2), s = U.norm(U.cross(nd, [rr(-1, 1), rr(-.3, 1), rr(-1, 1)])), b = P.length / 3;
        P.push(...U.mad(c, s, w), ...U.mad(c, s, -w), ...U.mad(c, nd, l)); const nn = U.norm(U.add(U.mul(r, .8), [0, .7, 0])); for (let q = 0; q < 3; q++) { N.push(...nn); E.push(0, frost * (q === 2 ? 1 : .35) * (r[1] > 0 ? 1 : .15), c[0], q === 2 ? 1 : 0); } I.push(b, b + 1, b + 2);
      }
    };
    // snow lying along one twig: a crooked little ridge, broken here and there, needles showing at its sides
    const cap = (a, d, L, W) => {
      const nu = o.cu, nv = o.cv, b = P.length / 3, sd = rnd() * 50, s = U.norm(U.cross([0, 1, 0], d)), up = U.norm(U.cross(d, s)), t0 = rr(.04, .22), t1 = rr(.86, 1.04);
      const h = (u, v) => { const t = U.lerp(t0, t1, u), c = U.mad(a, d, L * t); c[1] -= .10 * L * t * t; const lump = (.74 + .34 * U.n1(u * 4.5 + sd, 7) + .20 * U.n1(u * 11 + sd, 8)) * (.12 + .88 * U.ss(-.50, -.12, U.n1(u * 3.4 + sd, 5))), e = Math.pow(U.ss(0, .22, u) * U.ss(1, .74, u), .55), w = W * (1 - .45 * u) * lump * e * (1 + .30 * U.n1(u * 6 + sd + (v > 0 ? 9 : 0), 9)); return U.add(U.mad(c, s, v * w), U.mul(up, .0030 + W * .74 * lump * e * Math.pow(Math.max(1 - v * v, 0), .55) - .30 * w * v * v)); };
      for (let i = 0; i <= nu; i++) for (let j = 0; j <= nv; j++) { const u = i / nu, v = j / nv * 2 - 1, e = .03, p = h(u, v), x = U.sub(h(Math.min(u + e, 1), v), h(Math.max(u - e, 0), v)), z = U.sub(h(u, Math.min(v + e, 1)), h(u, Math.max(v - e, -1))); let n = U.norm(U.cross(x, z)); if (U.dot(n, up) < 0) n = U.mul(n, -1); if (!(U.len(x) > 1e-6)) n = up; P.push(...p); N.push(...n); E.push(1, 0, a[0], v * .8); }
      for (let i = 0; i < nu; i++) for (let j = 0; j < nv; j++) { const q = b + i * (nv + 1) + j, c = q + nv + 1; I.push(q, c, q + 1, q + 1, c, c + 1); }
    };
    for (let i = 0; i < o.twigs; i++) { const x = .10 + .86 * Math.pow((i + .5) / o.twigs, .92), s = i % 2 ? 1 : -1, L = (.40 * Math.pow(1 - x, .62) + .075) * rr(.82, 1.15), an = rr(42, 62) * D, a = [x, spine(x), 0], d = U.norm([Math.cos(an), -.16 + rr(-.10, .08), s * Math.sin(an)]); twig(a, d, L, Math.max(3, Math.round(o.nper * (L / .3))), rnd() < .45 ? rr(.3, 1) : .08); if (o.cu && rnd() < .84) cap(a, d, L * rr(.62, .96), rr(.0105, .0215)); }
    twig([.55, spine(.55), 0], U.norm([1, -.18, 0]), .46, o.nper * 2, .5); if (o.cu) cap([.55, spine(.55), 0], U.norm([1, -.18, 0]), .42, .023);
    // wood
    { const n = 6, m = 5, b = P.length / 3; for (let i = 0; i <= n; i++) { const x = i / n * .9, r = .013 * (1 - x) + .003; for (let k = 0; k < m; k++) { const a = k / m * TAU; P.push(x, spine(x) + Math.cos(a) * r, Math.sin(a) * r); N.push(0, Math.cos(a), Math.sin(a)); E.push(2, 0, x, 0); } } for (let i = 0; i < n; i++) for (let k = 0; k < m; k++) { const a = b + i * m + k, c = b + i * m + (k + 1) % m; I.push(a, a + m, c, c, a + m, c + m); } }
    // snow: a long soft pillow that has slumped between the twigs
    { const nu = o.pu, nv = o.pv, b = P.length / 3, ph = rnd() * 9, h = (u, v) => { const lob = .70 + .30 * Math.cos(u * TAU * 5.5 + ph + Math.sign(v) * 1.4 * Math.abs(v)); const w = (.315 * Math.pow(Math.max(1 - u, 0), .60) + .03) * U.ss(0, .16, u) * lob * o.pw; const x = .05 + .93 * u, z = v * w, th = .078 * Math.pow(Math.max(1 - v * v, 0), .5) * (.55 + .45 * U.n1(u * 6 + ph, 3) * .8 + .25) * Math.pow(U.ss(-.05, .15, u) * U.ss(1.04, .72, u), .6); return [x, spine(x) + .010 + th - .42 * w * v * v - .010 * Math.abs(v), z]; };
      for (let i = 0; i <= nu; i++) for (let j = 0; j <= nv; j++) { const u = i / nu, v = j / nv * 2 - 1, e = .02, p = h(u, v), a = U.sub(h(Math.min(u + e, 1), v), h(Math.max(u - e, 0), v)), c = U.sub(h(u, Math.min(v + e, 1)), h(u, Math.max(v - e, -1))); let n = U.norm(U.cross(c, a)); if (n[1] < 0) n = U.mul(n, -1); P.push(...p); N.push(...n); E.push(1, 0, u, v); }
      for (let i = 0; i < nu; i++) for (let j = 0; j < nv; j++) { const a = b + i * (nv + 1) + j, c = a + nv + 1; I.push(a, c, a + 1, a + 1, c, c + 1); } }
    return { P: f3(P), N: f3(N), E: f3(E), I: new Uint32Array(I) };
  }
  /* K.pines({ trees: [{x, z, H, only}] or a function (x, z, r) => height or 0 used on a loose grid, snow: true, col, clear }) */
  K.pines = function (o) {
    o = Object.assign({ snow: true, col: [.0125, .0310, .0250], col2: [.030, .066, .047], area: [-28, 28, -52, 14], lane: 2.2 }, o || {}); rnd = U.rng(o.seed || 4242); const sn = o.snow;
    const tpl = [bough({ twigs: 28, nper: 48, nl: .082, nw: .0026, pu: 26, pv: 10, pw: .50, cu: sn ? 9 : 0, cv: 4 }), bough({ twigs: 16, nper: sn ? 13 : 24, nl: .125, nw: .0080, pu: 14, pv: 6, pw: .85 }), bough({ twigs: 9, nper: sn ? 6 : 12, nl: .170, nw: .0200, pu: 7, pv: 4, pw: 1 }), bough({ twigs: 36, nper: 170, nl: .060, nw: .00105, pu: 40, pv: 12, pw: .36, cu: sn ? 16 : 0, cv: 6 })];
    if (!sn) for (const t of tpl) { const I = []; for (let i = 0; i < t.I.length; i += 3) if (t.E[t.I[i] * 4] !== 1) I.push(t.I[i], t.I[i + 1], t.I[i + 2]); t.I = new Uint32Array(I); }
    let trees = []; const nS = K.mv.shots.length;
    if (Array.isArray(o.trees)) trees = o.trees.map(t => Object.assign({}, t)); if (!Array.isArray(o.trees) || o.forest) { const [x0, x1, z0, z1] = o.area; for (let gx = x0; gx < x1; gx += 1.95) for (let gz = z0; gz < z1; gz += 1.75) { const x = gx + rr(-.75, .75), z = gz + rr(-.7, .7), a = rnd(), b = rnd(); if (Math.abs(x) < o.lane + .5 * U.n1(z * .35, x > 0 ? 5 : 6)) continue; const d = Math.abs(x); if (a > U.lerp(.80, .50, U.ss(2, 14, d))) continue; const H = typeof o.trees === 'function' ? o.trees(x, z, b) : typeof o.forest === 'function' ? o.forest(x, z, b) : U.lerp(3.4, 8.2, Math.pow(b, .8)) * U.lerp(.82, 1.12, U.ss(2, 7, d)); if (H > 0) trees.push({ x, z, H }); } }
    const ys = K.heights ? K.heights(trees.map(t => [t.x, t.z])) : trees.map(() => 0); trees.forEach((t, i) => { t.y = ys[i] - .12; t.s = hash(i, 5); });
    const sets = Array.from({ length: nS }, (_, sh) => {
      const m = K.mid(sh), e = m.eye, L = [[], [], [], []], TR = [], half = Math.atan(Math.tan(m.fov * D / 2) * 9 / 16 * 1.05) + .10;
      for (const t of trees) {
        if (t.only !== undefined && t.only !== sh) continue; const dx = t.x - e[0], dz = t.z - e[2], dist = Math.hypot(dx, dz), w = t.H * .235 + .32, ah = Math.hypot(m.F[0], m.F[2]) || 1, fd = (dx * m.F[0] + dz * m.F[2]) / ah, sd = Math.abs(dx * -m.F[2] + dz * m.F[0]) / ah; if (dist < w + .45) continue; // never plant a tree on the lens
        if (fd < -1 || sd > Math.max(fd, 0) * Math.tan(half) + w + .8) { if (dist > 9 || t.H > 20) continue; } if (fd > 0 && fd < U.len(U.sub(m.center, e)) && sd < w + .5) { K.warn(`shot ${sh + 1}: a pine at x ${t.x.toFixed(1)}, z ${t.z.toFixed(1)} would stand between lens and hero, left out`); continue; }
        const px = Math.tan(m.fov * D / 2) * 2 * Math.max(dist - w, .3) / F.H, lod = px < .0024 ? 3 : px < .0048 ? 0 : px < .0095 ? 1 : 2, nB = Math.round(U.lerp(58, 108, U.ss(3, 8, t.H)) * [1, .82, .62, 1][lod]), r = U.rng(Math.floor(t.s * 1e6)); TR.push(t.x, t.y, t.z, t.H, t.s, 0, 0, 0);
        for (let j = 0; j < nB; j++) { const q = Math.pow((j + .5) / nB, .80), y = (.42 + (Math.max(t.H, 1.2) - .55) * q) * Math.min(1, t.H / 1.2), len = (w * Math.pow(1 - q, .84) + .16) * (.84 + .32 * r()) * Math.min(1, t.H / 1.2), yaw = j * 2.39996 + r() * .5, pit = U.lerp(-.34, .42, Math.pow(q, 1.4)) + (r() - .5) * .16; L[lod].push(t.x, t.y + y, t.z, len, yaw, pit, (r() - .5) * .22, t.s, t.x, t.z, y / t.H, r()); }
      }
      return { L, TR };
    });
    const inst = (a, w) => { const n = a.length / w, S = Array.from({ length: w / 4 }, () => f3(n * 4)); for (let i = 0; i < n; i++) for (let s = 0; s < w / 4; s++) for (let k = 0; k < 4; k++) S[s][i * 4 + k] = a[i * w + s * 4 + k]; return { n, S }; };
    const U_ = { nA: o.col, nB: o.col2, fr: sn ? 1 : 0 };
    for (let sh = 0; sh < nS; sh++) {
      for (let l = 0; l < 4; l++) {
        const S = inst(sets[sh].L[l], 12); if (!S.n) continue; const t = tpl[l];
        F.item({
          name: 'pines', cast: 'f', defs: ['WORLD'], U: U_, vis: s => s === sh, geo: G.geo({ attrs: { aPos: [t.P, 3], aNor: [t.N, 3], aExt: [t.E, 4], aI0: [S.S[0], 4, 1], aI1: [S.S[1], 4, 1], aI2: [S.S[2], 4, 1] }, index: t.I, inst: S.n }),
          vs: `#include <vert>
in vec3 aPos,aNor;in vec4 aExt,aI0,aI1,aI2;out vec3 vP,vN;out vec4 vX;out vec2 vR;
void main(){float cy=cos(aI1.x),sy=sin(aI1.x),cp=cos(aI1.y),sp=sin(aI1.y),cr=cos(aI1.z),sr=sin(aI1.z);vec3 p=aPos*aI0.w,n=aNor;
p=vec3(p.x,p.y*cr-p.z*sr,p.y*sr+p.z*cr);n=vec3(n.x,n.y*cr-n.z*sr,n.y*sr+n.z*cr);p=vec3(p.x*cp-p.y*sp,p.x*sp+p.y*cp,p.z);n=vec3(n.x*cp-n.y*sp,n.x*sp+n.y*cp,n.z);
p=vec3(p.x*cy+p.z*sy,p.y,-p.x*sy+p.z*cy);n=vec3(n.x*cy+n.z*sy,n.y,-n.x*sy+n.z*cy);vec3 P=aI0.xyz+p;
#ifndef SHADOW
float w=aI2.z*aI2.z*.035+aExt.z*.010*aI0.w;P.x+=w*(sin(uTim.x*.9+aI1.w*40.)+.5*sin(uTim.x*2.1+aI1.w*70.+aI1.x));P.y+=.006*aExt.z*sin(uTim.x*1.7+aI1.x*3.);
#else
vec2 g=aI0.xz-uEye.xz*(aI0.y/max(uEye.y,.1));if(abs(g.x)<${f(o.clear === undefined ? 1.05 : o.clear)}&&g.y<4.&&g.y>-11.)P=vec3(0.,-900.,0.); // the gaffer's cut: no bough may throw its shadow on the hero's lane
#endif
vP=P;vN=n;vX=aExt;vR=vec2(aI2.w,length(P.xz-aI2.xy)/(aI0.w+.05));gl_Position=uVP*vec4(P,1.);}`,
          fs: `#include <surfFrag>
in vec3 vP,vN;in vec4 vX;in vec2 vR;uniform vec3 nA,nB;uniform float fr;out vec4 o;
void main(){vec3 N=normalize(vN),V=normalize(uEye.xyz-vP);Mat m=matDef();float in_=smoothstep(.10,.85,vR.y);
  if(vX.x<.5){m.alb=mix(nA,nB,vR.x*.6+.4*vX.w)*mix(.45,1.,in_);m.alb=mix(m.alb,vec3(.62,.68,.76),sat(vX.y)*.55*fr);m.wrap=vec3(.35);m.rough=.6;m.ao=mix(.25,1.,in_);if(dot(N,V)<0.)N=normalize(N-2.*V*dot(N,V)*.6);}
  else if(vX.x<1.5){m.alb=vec3(.86,.89,.93);m.wrap=vec3(.22,.26,.32);m.rough=.7;m.ao=mix(.55,1.,in_)*mix(.62,1.,1.-vX.w*vX.w*.7);vec4 b=n3(vP*14.),c=n3(vP*45.),e=n3(vP*170.);float px=uCamR.w*length(vP-uEye.xyz);N=normalize(N+b.xyz*.22+c.xyz*.20*smoothstep(1.5,.4,px*45.)+e.xyz*.20*smoothstep(1.5,.4,px*170.));m.alb*=1.+.05*e.w;if(dot(N,V)<0.&&!gl_FrontFacing)m.alb*=.6;}
  else{m.alb=vec3(.045,.030,.022);m.ao=.5;}
  o=vec4(shade(m,vP,N,normalize(vN),V),1.);}`
        });
      }
      const T = inst(sets[sh].TR, 8), g = U.grid(10, 6); if (T.n) F.item({
        name: 'trunks', cast: 'f', defs: ['WORLD'], U: U_, vis: s => s === sh, geo: G.geo({ attrs: { aUV: [g.uv, 2], aI0: [T.S[0], 4, 1], aI1: [T.S[1], 4, 1] }, index: g.ix, inst: T.n }),
        vs: `#include <vert>
in vec2 aUV;in vec4 aI0,aI1;out vec3 vP,vN;void main(){float a=aUV.x*TAU,r=(aI0.w*.0155+.035*min(1.,aI0.w))*(1.-aUV.y*.93)*(1.+.5*exp(-aUV.y*22.));vec3 n=vec3(cos(a),0.,sin(a));vP=aI0.xyz+vec3(0.,aUV.y*aI0.w*.97,0.)+n*r;vN=n;gl_Position=uVP*vec4(vP,1.);}`,
        fs: `#include <surfFrag>
in vec3 vP,vN;uniform float fr;out vec4 o;void main(){vec3 N=normalize(vN),V=normalize(uEye.xyz-vP);Mat m=matDef();float b=n3(vP*vec3(22.,5.,22.)).x;m.alb=vec3(.060,.040,.030)*(1.+.7*b);m.ao=.6;m.rough=.85;float s=fr*smoothstep(.15,.45,n3(vP*vec3(9.,3.,9.)).y+N.x*.35-.1);m.alb=mix(m.alb,vec3(.80,.84,.90),s*.8);N=normalize(N+vec3(b*.4,0.,b*.3));o=vec4(shade(m,vP,N,normalize(vN),V),1.);}`
      });
    }
  };

  // ---------------------------------------------------------------- grass, moss, crops: K.grass({ n, len, area:[x0,x1,z0,z1], col, col2, lean, skip:(x,z)=>bool })
  K.grass = function (o) {
    o = Object.assign({ n: 160000, len: .09, area: [-3, 3, -4, 4], col: [.055, .095, .022], col2: [.16, .20, .055], width: .0022, lean: .5, wind: 1, seed: 9 }, o || {}); const r = U.rng(o.seed), a0 = f3(o.n * 4), a1 = f3(o.n * 4), pts = []; let n = 0; const [x0, x1, z0, z1] = o.area;
    for (let i = 0; i < o.n; i++) { const x = U.lerp(x0, x1, r()), z = U.lerp(z0, z1, r()), a = r(), b = r(), c = r(), d = r(); if (o.skip && o.skip(x, z)) continue; pts.push([x, z]); a0.set([x, 0, z, a], n * 4); a1.set([b * TAU, o.len * U.lerp(.45, 1.15, c * c) * (o.lenAt ? o.lenAt(x, z) : 1), d, U.n1(x * 1.3, 3) + U.n1(z * 1.3, 4)], n * 4); n++; }
    const y = K.heights ? K.heights(pts) : pts.map(() => 0); for (let i = 0; i < n; i++) a0[i * 4 + 1] = y[i] - .004; const SEG = 5;
    return F.item({
      name: 'grass', cast: o.cast || 'ml', vis: o.vis, bs: () => [(x0 + x1) / 2, .1, (z0 + z1) / 2, Math.hypot(x1 - x0, z1 - z0) / 2 + .3], geo: G.geo({ attrs: { aI0: [a0.subarray(0, n * 4), 4, 1], aI1: [a1.subarray(0, n * 4), 4, 1] }, count: SEG * 2 + 2, inst: n, mode: G.gl.TRIANGLE_STRIP }), U: { gA: o.col, gB: o.col2, gK: [o.width, o.lean, o.wind, 0] },
      vs: `#include <vert>
in vec4 aI0,aI1;uniform vec4 gK;out vec3 vP,vT,vN;out vec4 vS;
vec3 at(float t){float L=aI1.y;vec3 d=vec3(cos(aI1.x),0.,sin(aI1.x));vec2 w=vec2(n3l(vec3(aI0.x*.5-uTim.x*.35,1.,aI0.z*.5),0.).x,n3l(vec3(aI0.x*2.-uTim.x*1.1,5.,aI0.z*2.),0.).y);float b=gK.y*(.35+.9*aI1.z);return aI0.xyz+vec3(0.,L*t*(1.-.30*b*t),0.)+d*L*b*t*t+vec3(w.x+.4*w.y+.15,0.,w.y*.4)*L*.55*gK.z*t*t;}
void main(){int id=gl_VertexID;float sd=float(id&1)*2.-1.,t=float(id>>1)/${SEG}.;vec3 P=at(t),T=normalize(at(min(t+.1,1.))-at(max(t-.1,0.)));vN=normalize(vec3(cos(aI1.x),.9,sin(aI1.x)));
#ifdef SHADOW
P=ribbon(P,T,gK.x*2.,sd);
#else
P=ribbon(P,T,gK.x*(1.-.85*t*t)*(.6+.8*aI1.z),sd);
#endif
vP=P;vT=T;vS=vec4(t,aI0.w,aI1.z,aI1.w);gl_Position=uVP*vec4(P,1.);}`,
      fs: `#include <hairFrag>
in vec3 vP,vT,vN;in vec4 vS;uniform vec3 gA,gB;out vec4 o;
void main(){vec3 V=normalize(uEye.xyz-vP),N=normalize(vN);vec3 a=mix(gA,gB,sat(vS.x*.55+vS.y*.35+vS.w*.12));if(dot(N,V)<0.)N=normalize(N-V*dot(N,V)*1.2);o=vec4(hairShade(a,vP,normalize(vT),N,V,.34,mix(.18,1.,smoothstep(0.,.8,vS.x)),14.,.55),1.);}`
    });
  };

  // ---------------------------------------------------------------- things in the air
  /* K.fall({ n, size, vel:[x,y,z] m/s, sway, tint:[r,g,b], glow, near }) : snow by default. glow > 0 makes embers or fireflies, vel up and warm tint. dust: tiny, slow */
  K.fall = function (o) {
    o = Object.assign({ n: 3200, size: 1, vel: [-.15, -.69, .02], sway: 1, tint: [1, 1, 1], glow: 0, near: 80, nearSize: 1 }, o || {});
    const vs = `#include <vert>
#include <mist>
#include <lampLite>
uniform vec4 bm,bs,keep,vel,tint;uniform vec4 fk;out vec2 vQ;out vec4 vC;out float vZ,vS;
void main(){float i=float(gl_InstanceID)+fk.x;vec3 h=h13(i*1.37+3.),g=h13(i*2.11+71.);vec3 v=vel.xyz*(.72+.56*h.y)+vec3(.05*(g.x-.5),0.,.06*(g.z-.5));vec3 b=fract(h+v*uTim.x/bs.xyz)*bs.xyz+bm.xyz;
  b+=vec3(sin(uTim.x*(1.1+g.y)+g.x*40.),.25*sin(uTim.x*(1.7+g.z)+g.y*30.),cos(uTim.x*(1.0+g.x)+g.z*50.))*.055*vel.w;
  float ze=dot(b-uEyeC.xyz,uCamF.xyz);vQ=vec2(float(gl_VertexID&1)*2.-1.,float(gl_VertexID>>1)*2.-1.);
  if(ze<fk.z){gl_Position=vec4(0.,0.,-9.,1.);vC=vec4(0.);return;}
  float sz=mix(.0020,.0052,pow(g.x,2.2))*fk.w;float r=sz*uFoc.z/ze,coc=min(abs(ze-uFoc.x)/ze*uFoc.y*uFoc.z/uFoc.x,150.);float R=sqrt(r*r+coc*coc)+.8;float a=min(r*r/(R*R)*1.5,1.);vS=coc/max(r,.5);
  vec3 d=normalize(b-uEyeC.xyz),L;vec3 E=lampE(b,L);float ph=.55+2.6*pow(max(dot(d,L),0.),3.);vec3 c=E*ph*.30;c/=1.+.75*max(c.r,0.); // a flake beside the flame glows, it does not glare
  float mp=.5+3.2*pow(max(dot(d,uMoonDir.xyz),0.),4.);c+=uMoonCol.rgb*mp*.34+uAmbUp.rgb*1.6;
  c*=tint.rgb;c+=tint.rgb*tint.w*(.55+.45*sin(uTim.x*(2.+5.*g.y)+g.x*40.));float s=length(b-uEyeC.xyz),T=exp(-mistTau(uEyeC.xyz,d,s));c=c*T+mistCol(d)*(1.-T);a*=mix(.35,1.,T)*smoothstep(fk.z,fk.z*1.5,ze);if(fk.x>0.){a=min(a,.5);c/=1.+.5*luma(c);} // near the lens: soft ghosts, never solid balls
  if(keep.w>0.){vec3 k=keep.xyz-uEyeC.xyz;float kz=dot(k,uCamF.xyz);vec2 q=vec2(dot(k,uCamR.xyz),dot(k,uCamU.xyz))/kz-vec2(dot(b-uEyeC.xyz,uCamR.xyz),dot(b-uEyeC.xyz,uCamU.xyz))/ze;if(ze<kz)a*=smoothstep(.6,1.3,(length(q)*kz-coc/uFoc.z*kz)/keep.w);} // no flake may cross his eyes
  vC=vec4(c,a);vZ=ze;gl_Position=uVPc*vec4(b,1.);gl_Position.xy+=vQ*R/vec2(${F.W / 2}.,${F.H / 2}.)*gl_Position.w;}`;
    const fs = `#include <frame>
#include <util>
#include <rand>
#include <depthTest>
in vec2 vQ;in vec4 vC;in float vZ,vS;out vec4 o;
void main(){float r=length(vQ);if(r>1.||vC.a<=.0)discard;float k=smoothstep(0.,.03,sceneZ()-vZ);float soft=smoothstep(1.,.25,r),disc=smoothstep(1.,.90,r)*(.80+.28*smoothstep(.55,.95,r));float s=mix(soft,disc,smoothstep(.6,3.,vS));float a=vC.a*s*k;o=vec4(vC.rgb*a,a);}`;
    const prog = G.prog('flakes', vs, fs), geo = G.geo({ attrs: {}, count: 4, mode: G.gl.TRIANGLE_STRIP, inst: 1 }), mk = i0 => ({ bm: [0, 0, 0, 0], bs: [1, 1, 1, 0], fk: [i0, 0, .5, 1], keep: [0, 0, 0, 0], vel: [...o.vel, o.sway], tint: [...o.tint, o.glow] }), far = mk((o.seed || 0) * 977), near = mk(9000 + (o.seed || 0) * 977);
    F.sprites.push({ name: 'fall', prog, vis: o.vis, geo: Object.assign({}, geo, { inst: o.n }), U: far, inst: () => o.n }); if (o.near) F.sprites.push({ name: 'fallnear', vis: o.vis, prog, geo: Object.assign({}, geo, { inst: o.near }), U: near, inst: () => o.near });
    const box = {}; K.update((P, S) => { // boxes hang in the world where the lens looks; the size of a shot sets their depth
      const b = box[S.sh] || (box[S.sh] = (() => { const m = K.mid(S.sh), d = U.len(U.sub(m.center, m.eye)), De = U.clamp(d * 3.2, 1.2, 18), w = De * Math.tan(m.fov * D / 2) * 1.5 + d * .5, c = U.mad(m.eye, m.F, De * .5 + d * .12), ex = [0, 1, 2].map(i => Math.max(w * (i === 1 ? 1.7 : 1.2), Math.abs(m.F[i]) * De)), n = U.mad(m.eye, m.F, d * .28), nx = [0, 1, 2].map(i => Math.max(d * .42, Math.abs(m.F[i]) * d * .42)); return { d, bm: U.sub(c, U.mul(ex, .5)), bs: ex, nm: U.sub(n, U.mul(nx, .5)), ns: nx }; })());
      far.bm = [...b.bm, 0]; far.bs = [...b.bs, 0]; near.bm = [...b.nm, 0]; near.bs = [...b.ns, 0]; const z = o.size * U.clamp(b.d / 4.2, .30, 1.7); far.fk = [far.fk[0], 0, b.d * .16, z]; near.fk = [near.fk[0], 0, b.d * .07, z * 1.1 * o.nearSize]; far.keep = near.keep = S.keep || [0, 0, 0, 0];
    });
  };

  // ---------------------------------------------------------------- soft clouds: one sorted list, lit by every light
  const MX = 900, srcs = []; let cl = null;
  function clouds() {
    if (cl) return; const tex = G.tex(MX, 2, { f: 'rgba32f', linear: false }), dat = f3(MX * 8), list = [];
    const it = cl = { name: 'clouds', U: { tQ: tex }, geo: G.geo({ attrs: {}, count: 4, mode: G.gl.TRIANGLE_STRIP, inst: MX }), n: 0, inst: () => it.n,
      prog: G.prog('clouds', `#include <vert>
uniform sampler2D tQ;out vec2 vQ;out vec3 vP;flat out vec4 vA;out float vZ;
void main(){vec4 a=texelFetch(tQ,ivec2(gl_InstanceID,0),0),b=texelFetch(tQ,ivec2(gl_InstanceID,1),0);vQ=vec2(float(gl_VertexID&1)*2.-1.,float(gl_VertexID>>1)*2.-1.);vec2 q=mat2(cos(b.z),sin(b.z),-sin(b.z),cos(b.z))*vQ;
vP=a.xyz+(uCamR.xyz*q.x+uCamU.xyz*q.y)*a.w;vA=vec4(b.xyw,a.w);vZ=dot(vP-uEye.xyz,uCamF.xyz);vQ=q;gl_Position=uVP*vec4(vP,1.);}`, `#include <surfFrag>
#include <depthTest>
uniform sampler2D tQ;in vec2 vQ;in vec3 vP;flat in vec4 vA;in float vZ;out vec4 o;
void main(){float r=length(vQ);if(r>1.)discard;float k=smoothstep(0.,max(vA.w*.5,.012),sceneZ()-vZ);bool pw=vA.y<5.;vec3 q=vec3(vQ*(pw?1.75:1.15),vA.y*7.)+vec3(vA.y*31.,0.,vA.z);
float n=n3(q).x*.55+n3(q*2.1+3.).y*.32+n3(q*4.6+7.).z*.20;float dn=smoothstep(1.,.15,r+n*(pw?.95:.62))*smoothstep(1.,.60,r);float a=dn*vA.x*k*smoothstep(.12,.35,vZ);if(a<.002)discard;
vec3 V=normalize(uEye.xyz-vP);vec3 N=normalize(uCamR.xyz*(vQ.x+n*.5)+uCamU.xyz*(vQ.y+n*.4)+V*sqrt(max(1.-r*r,0.05)));vec3 L;vec2 j=shJ();vec3 E=lampE(vP,L);float ph=.45+.9*pow(max(dot(-V,L),0.),3.);
if(!pw)E=mix(E,vec3(luma(E))*vec3(1.10,1.,.90),.60)*.50*1.2/max(uLampCol.r,1.2);
vec3 c=E*exp(-lampTh(vP,vec3(0.),j)*16.)*(.50+.50*sat(dot(N,L)*.6+.4))*(.75+1.3*pow(max(dot(-V,L),0.),3.))*.34;
c+=uMoonCol.rgb*exp(-moonTh(vP,vec3(0.),j.yx)*9.)*(.45+1.9*pow(max(dot(-V,uMoonDir.xyz),0.),2.))*sat(dot(N,uMoonDir.xyz)*.5+.5)*.34;
vec3 B=bounceE(vP,L);c+=uDomeCol.rgb*exp(-domeTh(vP,vec3(0.),j)*12.)*.16+B*.17+uAmbUp.rgb*.35+E*vec3(.026,.020,.015); // in the shade it is simply shaded snow
o=vec4(c*a,a);}`) };
    F.sprites.push(it);
    K.update((P, S) => { list.length = 0; for (const s of srcs) s(P, S, list); const e = S.cam.eye, f = S.cam.F; for (const q of list) q[6] = U.dot(U.sub(q[0], e), f); list.sort((a, b) => b[6] - a[6]); it.n = Math.min(list.length, MX); if (!it.n) return; for (let i = 0; i < it.n; i++) { const q = list[i]; dat.set([q[0][0], q[0][1], q[0][2], q[1]], i * 4); dat.set([q[2], q[3], q[4], q[5]], (MX + i) * 4); } G.upd(tex, dat); });
  }
  /* K.puffs((P, S, add) => add([x,y,z], radius, alpha, seed 0..1, spin, evolve, warm?)) : smoke, steam, dust, magic. Keep alpha under .5, move many small ones */
  K.puffs = f => { clouds(); srcs.push((P, S, list) => f(P, S, (p, r, a, s, q, e, warm) => { if (a > .002 && r > 0) list.push([p, r, a, (s || 0) + (warm ? 10 : 0), q || 0, e || 0]); })); };
  // breath: K.breath([times, or [time, strength]], P => ({ m: mouth point, d: direction, v: walking velocity }))
  K.breath = function (L, at, pose) {
    K.puffs((P, S, add) => { L.forEach((q_, bi) => { const [tb, k] = Array.isArray(q_) ? q_ : [q_, 1]; if (K.shotOf(tb) !== S.sh) return; const n = 46, dur = .8 * (.6 + .4 * k); for (let i = 0; i < n; i++) { const h = q => hash(9000 + bi * 100 + i, q), t0 = tb + dur * Math.pow((i + .5) / n, 1.1), a = P.t - t0, life = .95 + .65 * h(1); if (a <= 0 || a > life) continue; const o = Object.assign({ v: [0, 0, 0] }, at(K.mv.pose(t0, S.sh))), env = Math.sin(Math.PI * (i + 1) / (n + 1)), tau = .20, e = tau * (1 - Math.exp(-a / tau)), v = U.add(U.mul(o.d, (.50 + .5 * env) * (.8 + .4 * h(2))), [-.40 + (h(3) - .5) * .34, -.02 + (h(4) - .5) * .24, 0]), V = o.v || [0, 0, 0], p = U.add(U.add(o.m, U.mul(U.add(v, V), e)), [-.28 * (a - e), .10 * (a - e), 0]), u = a / life; add(p, U.lerp(.013, .10 + .07 * h(6), 1 - Math.exp(-a * 1.7)) * (o.size || 1), .20 * k * (.4 + .6 * env) * U.ss(.02, .22, a) * Math.pow(1 - u, 1.2), h(7), h(8) * TAU + a * .3 * (h(9) - .5), a * .9, true); } }); });
  };
  // powder or dust thrown by every step: K.stepPuffs(t => walk.prints(t, 2), { amount, grains, color })
  K.stepPuffs = function (prints, o) {
    o = Object.assign({ amount: 1, grains: 1, color: [1, 1, 1] }, o || {}); clouds(); const y0 = W.depth || 0;
    srcs.push((P, S, list) => { for (const p of prints(P.t)) { const s = p.scale || 1; for (let e = 0; e < 2; e++) { const age = p.tau - (e ? p.stance + .015 : 0); if (age < 0 || age > 1.4) continue; const n = Math.round((e ? 34 : 90) * Math.min(o.amount, 1.4)); for (let i = 0; i < n; i++) { const h = k => hash(p.id * 256 + e * 128 + i, k), d0 = e ? h(9) * .05 : .012 + .105 * U.ss(-.8, .8, Math.sin(h(2) * TAU)) + h(9) * .03, a = age - d0, life = U.lerp(.55, 1.2, h(1)); if (a <= 0 || a > life) continue; const u = a / life, tau = .22, k = tau * (1 - Math.exp(-a / tau)); let x, y = y0, z, v; if (e) { x = p.x + (h(2) - .5) * .12 * s; z = p.z + (.20 + h(3) * .06) * s; v = [(h(4) - .5) * .35, .30 + .55 * h(5), .45 + .75 * h(6)]; } else { const an = h(2) * TAU, c = Math.cos(an), q = Math.sin(an), j = .84 + .34 * h(10); x = p.x + c * .072 * j * s; z = p.z + (.055 + q * .165 * j) * s; const sp = .22 + .85 * h(4) * h(4); v = [c * sp, .05 + .52 * h(5) * h(5), q * sp * .9 + .08]; } v = U.mul(v, Math.sqrt(s)); const r = s * U.lerp(.010, U.lerp(.028, .086, h(7) * h(7)), 1 - Math.exp(-a * 3.8)), py = Math.max(y + v[1] * k - .24 * Math.max(a - .10, 0) ** 2, y0 - .005 + r * .18); list.push([[x + v[0] * k, py, z + v[2] * k - .03 * a], r, Math.min(o.amount, 1) * (e ? .50 : .60) * U.ss(0, .04, a) * Math.pow(1 - u, 1.4), h(8), h(3) * TAU, a * .8]); } } } });
    if (!o.grains) return; const PER = 760, EV = 6, ev = f3(EV * 4), it = { name: 'grains', U: { ev, gk: [1, y0, o.grains, 0], gc: o.color }, geo: G.geo({ attrs: {}, count: 4, mode: G.gl.TRIANGLE_STRIP, inst: PER * EV }), inst: () => PER * EV,
      prog: G.prog('grains', `#include <vert>
#include <mist>
#include <lampLite>
uniform vec4 ev[${EV}];uniform vec4 gk;uniform vec3 gc;out vec2 vQ;out vec4 vC;out float vZ;
void main(){int e=gl_InstanceID/${PER};float i=float(gl_InstanceID-e*${PER});vec4 E=ev[e];vQ=vec2(float(gl_VertexID&1)*2.-1.,float(gl_VertexID>>1)*2.-1.);vec3 h=h13(i*1.7+E.w*13.1),g=h13(i*3.1+E.w*7.7+50.);float toe=step(0.,-E.w);float a=E.z+.03-h.z*.03-(1.-toe)*(.012+.105*smoothstep(-.8,.8,sin(h.x*TAU)));
if(a<0.||a>1.1){gl_Position=vec4(0.,0.,-9.,1.);vC=vec4(0.);vZ=0.;return;}
float an=h.x*TAU;vec3 p,v;if(toe>.5){p=vec3(E.x+(h.x-.5)*.11*gk.x,gk.y-.01*gk.x,E.y+(.20+h.y*.05)*gk.x);v=vec3((g.x-.5)*.7,.5+1.25*g.y,.5+1.5*g.z);}else{p=vec3(E.x+cos(an)*.070*gk.x,gk.y+.002,E.y+(.055+sin(an)*.165)*gk.x);float s=.25+1.05*g.x*g.x;v=vec3(cos(an)*s,.26+.80*g.y*g.y,sin(an)*s+.1);}
float tau=.55,k=tau*(1.-exp(-a/tau));v*=sqrt(gk.x);vec3 q=p+v*k;q.y-=9.81*.80*(tau*(a-k));float gone=smoothstep(gk.y-.01*gk.x,gk.y-.002*gk.x,q.y);
float ze=dot(q-uEyeC.xyz,uCamF.xyz);vec3 e3=h13(i*2.3+E.w*5.9+19.);if(toe>.5&&e3.x>.55)gone=0.;float sz=mix(.00015,.00150,pow(e3.y,3.5))*gk.z;float r=sz*uFoc.z/ze,coc=min(abs(ze-uFoc.x)/ze*uFoc.y*uFoc.z/uFoc.x,60.);float R=sqrt(r*r+coc*coc)+.6;
vec3 L;vec3 El=lampE(q,L);vec3 d=normalize(q-uEyeC.xyz);vec3 c=El*(.45+1.6*pow(max(dot(d,L),0.),3.))*.30+uMoonCol.rgb*(.4+2.4*pow(max(dot(d,uMoonDir.xyz),0.),3.))*.26+uAmbUp.rgb;c*=gc;c*=mix(.35,1.35,e3.z*e3.z);
vC=vec4(c,min(r*r/(R*R)*1.4,1.)*gone);vZ=ze;gl_Position=uVPc*vec4(q,1.);gl_Position.xy+=vQ*R/vec2(${F.W / 2}.,${F.H / 2}.)*gl_Position.w;}`, `#include <frame>
#include <util>
#include <rand>
#include <depthTest>
in vec2 vQ;in vec4 vC;in float vZ;out vec4 o;void main(){float r=length(vQ);if(r>1.||vC.a<.003)discard;float a=vC.a*smoothstep(1.,.45,r)*smoothstep(-.004,.004,sceneZ()-vZ);o=vec4(vC.rgb*a,a);}`) };
    F.sprites.push(it); K.update(P => { ev.fill(-9); let k = 0; for (const p of prints(P.t)) { it.U.gk = [p.scale || 1, y0, o.grains, 0]; if (k < EV) { ev.set([p.x, p.z, p.tau - .03, p.id % 97], k * 4); k++; } if (p.tau > p.stance && k < EV) { ev.set([p.x, p.z, p.tau - p.stance - .01, -(p.id % 97) - 1], k * 4); k++; } } });
  };
  // glitter lying on the ground: single crystals that flash when they mirror a light. needs K.ground
  K.sparkle = function (o) {
    o = Object.assign({ n: 26000, strength: 1 }, o || {}); const n = o.n, uB = { sb: [0, 0, 1, 1] };
    F.sprites.push({ name: 'sparkle', U: uB, vis: o.vis, geo: G.geo({ attrs: {}, count: 4, mode: G.gl.TRIANGLE_STRIP, inst: n }), inst: () => n,
      prog: G.prog('sparkle', `#include <vert>
#include <lampLite>
#include <groundTex>
uniform vec4 sb;out vec2 vQ;flat out vec3 cL,cM,wP;out float vZ;flat out float vS;
void main(){float i=float(gl_InstanceID);vec3 h=h13(i*1.31+7.),g=h13(i*2.17+31.);vec2 q=h.xy*2.-1.;q=sign(q)*pow(abs(q),vec2(1.3));vec2 p=sb.xy+q*sb.z;vec3 P=vec3(p.x,hAt(p)+.0007,p.y);
  vQ=vec2(float(gl_VertexID&1)*2.-1.,float(gl_VertexID>>1)*2.-1.);vec3 L;vec3 E=lampE(P,L),V=normalize(uEyeC.xyz-P);float ca=mix(.40,1.,g.x),a=g.y*TAU,sa=sqrt(1.-ca*ca);vec3 n=vec3(sa*cos(a),ca,sa*sin(a));
  cL=E*pow(max(dot(n,normalize(L+V)),0.),220.)*(6.+26.*g.z*g.z)*sb.w;cM=uMoonCol.rgb*pow(max(dot(n,normalize(uMoonDir.xyz+V)),0.),130.)*(4.+14.*g.z*g.z)*sb.w;wP=P;
  float ze=dot(P-uEyeC.xyz,uCamF.xyz);vZ=ze;if(ze<.15||max(max(cL.x,cM.z),cM.x)<.12||regIn(p)<.5){gl_Position=vec4(0.,0.,-9.,1.);return;}
  float r=mix(.00028,.00062,h.z*h.z)*uFoc.z/ze,coc=min(abs(ze-uFoc.x)/ze*uFoc.y*uFoc.z/uFoc.x,80.);float R=sqrt(r*r+coc*coc)+.7;float k=min(r*r/(R*R)*1.6,1.);cL*=k;cM*=k;vS=coc;
  gl_Position=uVPc*vec4(P,1.);gl_Position.xy+=vQ*R/vec2(${F.W / 2}.,${F.H / 2}.)*gl_Position.w;}`, `#include <surfFrag>
#include <depthTest>
in vec2 vQ;flat in vec3 cL,cM,wP;in float vZ;flat in float vS;out vec4 o;
void main(){float r=length(vQ);if(r>1.||sceneZ()<vZ-.010-.02*step(3.,vS))discard;float s=mix(smoothstep(1.,.1,r),smoothstep(1.,.86,r)*(.8+.3*r),smoothstep(1.5,5.,vS));
vec3 c=cL*(lampTh(wP,vec3(0.,1.,0.),vec2(0.))>.012?0.:1.)+cM*(moonTh(wP,vec3(0.,1.,0.),vec2(0.))>.012?0.:1.);o=vec4(c*s,0.);}`, ['WORLD']) });
    K.update(() => { const r = G.globals.reg; uB.sb = [r[0], r[1], r[2] * .8, o.strength]; });
  };
})();

``````

</details>

<details>
<summary>kit/index.html</summary>

``````html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>film</title>
<style>
  html,body{margin:0;height:100%;background:#05070c;overflow:hidden}
  #film{display:block;position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);width:min(100vw,56.25vh);height:min(100vh,177.7778vw)}
  #note{position:absolute;inset:0;display:grid;place-items:center;color:#aaa;font:15px/1.4 Georgia,serif}
</style>
</head>
<body>
<canvas id="film" width="1080" height="1920"></canvas>
<div id="note">building the set…</div>
<script src="engine/util.js"></script>
<script src="engine/gl.js"></script>
<script src="engine/glsl.js"></script>
<script src="engine/sculpt.js"></script>
<script src="engine/camera.js"></script>
<script src="engine/kit.js"></script>
<script src="engine/rig.js"></script>
<script src="engine/strands.js"></script>
<script src="engine/world.js"></script>
<script src="engine/parts.js"></script>
<script src="engine/people.js"></script>
<script src="movie.js"></script>
<script src="engine/main.js"></script>
</body>
</html>

``````

</details>

<details>
<summary>references/craft.md</summary>

``````md
# Craft: what makes these frames look expensive

Learned the hard way. Read before sculpting and lighting.

## Design
- Decide the silhouette first: one big simple form, one middle form, one small surprise. Squint: if it could be anyone, change the proportions, not the details.
- Exaggerate. Storybook heads are a quarter to a third of the height. Small feet under a big body are funny, big boots under a small body are sweet.
- Three materials that light differently: one rough (wool, fur, snow), one soft (skin, wax), one that shines (metal, glass, wet nose, buttons).
- Objects and logos need a story too: what lights them, what passes by, what they stand on. Give them dust, a scratch, a reflection.

## Faces
- Appeal is in the eyes: big iris, clear catchlight, lids that touch the iris. Eyes turned a touch outward (`yaw` .19 to .25), or round faces look cross-eyed.
- A face without a smile in the cheeks looks dead: `smile` never below .3 for a friendly hero, near 1 at the end, brow up with it.
- Fur stays short round the eyes, nose and mouth, and begins close to them: a wide bare ring looks like an old mask.
- Hats, fringes and brows must not shade both eyes. If they do, lower the key or raise the fill.
- Creatures: eyes low and wide apart, short muzzle, small nose. Set cheeks before anything else.
- Things that are not alive (a snowman, a toy, a kettle) act with the whole body: lean, tilt, squash, look. Give them eyes the light can catch: glossy coal, buttons, glass. Build every joint so it looks made, not stuck on: a stone pressed in, a twig with bark and a fork, snow lumps with finger marks.

## Light
- Put the key where the story says, 30 to 60 degrees to one side of the lens and a little above the eyes. A lamp held low is fine if the fill card (`fill` 1.3) opens the eyes.
- Check the key is not behind the hero as seen from the lens in any shot. Move the lamp hand towards the camera if it is.
- The moon draws edges only: behind the hero, over the other shoulder from the key. A second warm light spoils it.
- Snow and sand near the key burn out first: lower `stops` by .3 before you touch exposure.
- Background: darker or cooler than the hero, never black. Mist between the layers makes the size of a place. A moon in the frame, a lit window or a gap in the trees gives the eye a second thing.
- Let the key be seen falling. In a wide the lamp's light makes a warm pool on the ground round the hero, warms the nearest tree or wall, and dies away before the edges of the frame. For that the source sits low and close: hand or chest height, under 1 m from the body, never on a pole above the head. Look at the ground: if it has one even colour, the light is wrong.
- Contrast sells it: about three quarters of a night frame is darker than middle grey, one side of the body clearly darker than the other, long soft shadows on the ground. Keep the moon low (`dir` y about .5) and weak, and `fill` near 1 in wides. Raise the fill (1.3 to 1.5) only in the face shot.
- Squint at the sheet in the first round: a warm island in a cool dark frame, or an evenly lit toy on a table? The second means the light comes before any detail work.
- If it looks flat: less fill, less haze, key further to the side. If it looks dirty: more fill, more horizon colour, less vignette.

## Camera
- Wide 28 to 35 degrees fov from 5 to 7 m, face 24 to 30 from 2 to 3 m. Wider lenses than 40 make cheap faces.
- Eye level of the hero or lower. Looking down makes them small, use it once.
- Move in one smooth line: `const e = U.sss(-.3, 3, t)`, so it is already moving on the first frame and still moving on the cut.
- Follow the sway of the hero by half: fully locked looks like a game, not at all loses the frame.
- Depth of field: about .012 for people at 3 m, .004 to .006 for things under 30 cm close up. Focus on the nearer eye.
- Trees stand clear of the lane between lens and hero. The kit warns when one is in the way.

## Motion
- Judge the walk on a strip from the side before anything else.
- Give each action time: .3 s to get ready, the move, .5 s to settle. Overshoot a little, then come back.
- Holding a pose: keep breathing, drifting, blinking. Two still frames in a row look like a crash.
- Let one thing trail on every body: scarf, ear, tail, tassel, lamp.

## Traps
- GLSL here often sits on one line: a `//` comment there swallows the rest. Use `/* */`.
- Write floats with a dot in GLSL (`1.`, not `1`). In JS template strings use `KIT.num(x)` and `KIT.v3(c)`.
- "touches its box": make the box larger, or that side has a hole.
- A long coat hides the legs: shorten it if the walk is the story.
- Closed hands go round things: put the handle at `KIT.grip`, then check a crop.
- Fur longer than the gap between two parts grows through the neighbour. Shorten it there.
- Too slow (over 2.5 s per frame in `check`)? Fewer strands and grass blades first, then `passes` 24, then `vis` per shot. Never fewer than 24 passes in the final.
- Exploding brightness or black speckles come from dividing by zero or a `pow` of a negative number in your own GLSL.

``````

</details>

<details>
<summary>references/example-creature/movie.js</summary>

``````js
'use strict';
/* Example: "a little forest creature follows a firefly". 7 s, 3 shots. Read it for the shape of a film, never for its look. */
const { ground, grass, pines, fall, puffs, part, fur, eyes, glow, tube } = KIT, V = U;

// 1. MOTION: the walk decides everything else. size .42 = a creature about 60 cm tall
const walk = RIG.walk({ size: .42, step: .42, stride: .15, width: .20, bounce: 1.5, sway: 1.5, out: 9, skeleton: { hip: .20, thigh: .22, shin: .20 } });
const T0 = 2.6, T1 = 4.4, END = 7;
const lookY = RIG.keys([[0, 16], [2.6, 14], [4.4, 26], [5.2, 24], [5.7, -4, 0], [7, -2]]), lookP = RIG.keys([[0, -8], [4.4, -12], [5.2, -12], [5.7, 3], [7, 2]]), smile = RIG.keys([[0, .3], [5.4, .3], [6.1, 1, 0], [7, 1]]);
const springs = RIG.springs({ ear: { p: P => V.pt(P.top, [0, .25, 0]), w: 15, z: .22, k: 1.0 }, belly: { p: P => V.pt(P.pel, [0, .1, .1]), w: 19, z: .3, k: .4 } });
function pose(t, sh, raw) { // raw = called by the springs themselves
  const P = walk.kin(t, { look: [lookY(t) * .5, 0, 0] });
  P.top = V.at(V.pt(P.pel, [0, .10, 0]), V.euler(lookY(t) * V.D * .7, (4 + lookP(t)) * V.D, .03 * Math.sin(P.ph * 6.283)));
  P.center = [0, .34, P.rootZ];
  P.fly = V.add([.19 + .035 * Math.sin(t * 1.9), .53 + .035 * Math.sin(t * 2.7 + 1), P.rootZ + .30 + .04 * Math.sin(t * 1.3)], [U.n1(t * 2.1, 4) * .025, U.n1(t * 2.6, 5) * .02, U.n1(t * 2.3, 6) * .02]);
  if (!raw) P.o = springs(t, sh); return P;
}

// 2. LIGHT: the firefly is the key light, the moon only draws edges
const light = stops => (t, P) => KIT.light('night', { key: { pos: P.fly, on: V.add(P.center, [0, .05, .16]), stops, color: [1, .74, .30], size: .012, mist: .004, flicker: KIT.flicker(t) }, clear: 1.6, sun: { rim: 1.6 }, sky: { horizon: [.022, .060, .085], up: [.014, .032, .050] } });

KIT.movie({
  pose, 
  shots: [
    { to: T0, cam: (t, P) => { const e = V.sss(-.3, 2.8, t); return { eye: V.add([V.lerp(-.75, -.45, e), V.lerp(.62, .36, e), V.lerp(2.9, 2.3, e) + P.rootZ * .55], KIT.drift(t, .006, 1)), at: [.05, V.lerp(.46, .42, e), P.rootZ], fov: 28, lens: .010, focus: P.top.o }; }, light: light(.35) },
    { to: T1, cam: (t, P) => ({ eye: V.add([.30, .075, 1.02 + .3 * (t - T0) * .5 + walk.v * T0], KIT.drift(t, .003, 4)), at: [.02, .10, P.rootZ + .12], fov: 26, lens: .0045, focus: [.05, .05, P.rootZ + .12] }), light: light(.1) },
    { to: END, cam: (t, P) => { const e = V.sss(4.2, 7.4, t), s = P.top.o[0] * .5; return { eye: V.add([-.10 + s, .40, P.rootZ + V.lerp(1.72, 1.50, e)], KIT.drift(t, .003, 7)), at: [.045 + s, .455, P.rootZ], fov: 25, lens: .0065, focus: V.pt(P.top, [.04, .10, .19]) }; }, light: light(0), keep: P => [...V.pt(P.top, [0, .1, .2]), .12] }
  ],
  build() {
    // 3. SET
    ground({ kind: 'moss', prints: t => walk.prints(t, 10), path: .30 });
    grass({ n: 90000, len: .10, area: [-2.6, 2.6, -4.5, 3], skip: (x, z) => Math.abs(x) < .24 + .10 * U.n1(z * 3, 2) && true, col: [.030, .060, .022], col2: [.10, .16, .05] });
    pines({ snow: false, forest: true, lane: 1.5, area: [-16, 16, -34, 4], seed: 12 });
    fall({ n: 500, size: .55, vel: [.03, .02, .03], sway: 1.6, tint: [.8, 1, .7], near: 26 }); // pollen
    // 4. HERO: one smooth sculpt posed by two bones. Rest space = metres, feet at y 0
    const E = eyes({ c: [.066, .118, .122], r: .040, yaw: .24, iris: [.16, .085, .028], irisSize: .74, pupil: .62, open: [.80, .62], tilt: 0, on: () => body });
    const body = part('body', {
      box: [[-.26, -.17, -.24], [.26, .47, .25]], h: .0021, glsl: E.glsl + `
float ears(vec3 q){vec3 e=q-vec3(.085,.235,-.02);e.xy*=r2(.30);float d=ell(e,vec3(0.,.085,0.),vec3(.034,.105,.018));return smax(d,-ell(e,vec3(0.,.085,.017),vec3(.020,.082,.010)),.008);}
`, map: `vec4 map(vec3 p){vec3 q=vec3(sqrt(p.x*p.x+1e-4),p.yz);
  float d=ell(p,vec3(0.,.02,0.),vec3(.180,.155,.160));d=smin(d,ell(p,vec3(0.,.125,.010),vec3(.158,.135,.142)),.09);
  d=smin(d,ell(q,vec3(.062,.048,.105),vec3(.062,.048,.050)),.04);              // cheeks
  d=smin(d,ears(q),.022);float lid;d=lids(d,p,lid);
  float nose=ell(p,vec3(0.,.078,.166),vec3(.0175,.0125,.012));float sn=ell(p,vec3(0.,.060,.140),vec3(.040,.030,.030));d=smin(d,sn,.03);
  vec3 m=p-vec3(0.,.040+3.2*p.x*p.x,0.);float mo=length(vec2(m.y,max(.150-p.z,0.)))-.0022;d=smax(d,-smax(mo,abs(p.x)-.028,.003),.004);
  float isN=step(nose,d);d=smin(d,nose,.004);return vec4(d,isN,lid,smoothstep(.006,-.004,ears(q)));}`,
      deform: E.head + 'vec3 deform(vec3 p){return blink(p);}', uniforms: { eyeK: [0, 0, 0, 0] },
      bones: [[0, 0, 0], [0, .10, 0], [0, .24, -.02]], weights: 'float u=smoothstep(-.02,.14,p.y);w[2]=smoothstep(.25,.42,p.y);w[0]=1.-u;w[1]=u*(1.-w[2]);',
      mat: 'if(x.x>.5)plastic(m,N,s,vec3(.035,.018,.018),.28,.7);else skin(m,N,s,mix(vec3(.30,.16,.09),vec3(.55,.24,.18),x.z),.1+.6*x.z);'
    });
    fur(body, { n: 230000, clump: .011, lay: .55, droop: .15, width: .00042,
      len: (p, x) => { const s = p[0] < 0 ? -1 : 1, e = U.len(U.sub(p, [s * .070, .118, .150])), face = U.ss(.036, .058, e), nose = U.ss(.018, .034, U.len(U.sub(p, [0, .076, .170]))), ear = 1 - .75 * U.ss(.30, .34, p[1]) * (p[2] > -.015 ? 1 : 0); return x[0] > .5 || x[1] > .6 ? 0 : (.007 + .025 * U.ss(.05, .11, e) * U.ss(.03, .10, U.len(U.sub(p, [0, .06, .165])))) * face * nose * ear; },
      comb: 'vec3(p.x*2.,-.8,-.25)', color: 'mix(vec3(.30,.155,.070),vec3(.68,.50,.32),sat(smoothstep(.05,-.02,p.y+.15*abs(p.x))*smoothstep(-.02,.10,p.z)+smoothstep(.055,.03,length(vec2(abs(p.x)-.070,p.y-.172)))*.7))*mix(.75,1.1,t)' });
    const foot = part('foot', { box: [[-.055, -.010, -.065], [.055, .100, .125]], h: .0014, map: `vec4 map(vec3 p){float d=ell(p,vec3(0.,.026,.030),vec3(.036,.028,.062));d=smin(d,ell(p,vec3(0.,.045,-.012),vec3(.030,.040,.032)),.03);vec3 q=p;q.x=abs(q.x);d=smin(d,ell(q,vec3(.017,.018,.078),vec3(.0165,.017,.022)),.008);d=smin(d,ell(p,vec3(0.,.019,.086),vec3(.015,.018,.022)),.008);return vec4(smax(d,-p.y,.006),0.,0.,0.);}`, mat: 'leather(m,N,s,vec3(.16,.085,.05),.3,.25);' });
    const foot2 = part('foot2', Object.assign({}, foot.o)); [foot, foot2].forEach(f => fur(f, { n: 26000, len: p => p[2] > .055 || p[1] < .02 ? .003 : .016, clump: .007, width: .0004, lay: .5, color: 'vec3(.30,.155,.070)' }));
    const legs = [0, 1].map(i => tube('leg' + i, { rad: [.05, .045, .04, .036], mat: 'felt(m,N,s,vec3(.22,.11,.05));' }));
    const fly = glow({ color: [1, .72, .28], r: .075 });

    // 5. PUT EVERYTHING IN PLACE, every sub-frame
    KIT.update((P, S) => {
      const ear = U.at(U.add(U.pt(P.top, [0, .14, -.02]), U.mul(P.o.ear, .5)), U.compose(U.at([0, 0, 0], P.top), U.euler(0, -P.o.ear[2] * 4, P.o.ear[0] * 4)));
      body.pose([P.pel, P.top, ear]); body.fur.sway(U.mul(P.o.belly, .5));
      E.set(U.compose(P.top, U.at([0, -.10, 0], U.I())), { blink: RIG.blink(P.t, [1.4, 5.35, 6.5]), squint: smile(P.t), look: [lookY(P.t) * .55, -lookP(P.t) * .7] });
      P.legs.forEach((l, i) => { [foot, foot2][i].at(U.at(U.pt(l.foot.frame, [0, -.042, 0]), l.foot.frame)); legs[i].set(l.hip, l.knee, U.pt(l.foot.frame, [0, .01, 0])); });
      fly.set(P.fly, 1.1 + .25 * Math.sin(P.t * 9), .075);
    });
  }
});

``````

</details>

<details>
<summary>references/example-creature/sound.json</summary>

``````json
{ "duration": 7,
  "events": [
    { "t": 0, "type": "wind", "dur": 7, "gain": -38, "pitch": 0.8 },
    { "t": 0, "type": "night", "dur": 7, "gain": -40, "far": 0.4 },
    { "t": 0.15, "type": "step", "on": "grass", "gain": -24, "pitch": 1.7, "pan": 0.05 },
    { "t": 0.57, "type": "step", "on": "grass", "gain": -24, "pitch": 1.6, "pan": -0.05 },
    { "t": 0.99, "type": "step", "on": "grass", "gain": -23, "pitch": 1.7, "pan": 0.05 },
    { "t": 1.41, "type": "step", "on": "grass", "gain": -22, "pitch": 1.6, "pan": -0.05 },
    { "t": 1.83, "type": "step", "on": "grass", "gain": -21, "pitch": 1.7, "pan": 0.05 },
    { "t": 2.25, "type": "step", "on": "grass", "gain": -20, "pitch": 1.6, "pan": -0.05 },
    { "t": 2.67, "type": "step", "on": "grass", "gain": -10, "pitch": 1.4, "pan": 0.2 },
    { "t": 3.09, "type": "step", "on": "grass", "gain": -10, "pitch": 1.3, "pan": -0.2 },
    { "t": 3.51, "type": "step", "on": "grass", "gain": -9, "pitch": 1.4, "pan": 0.2 },
    { "t": 3.93, "type": "step", "on": "grass", "gain": -8, "pitch": 1.3, "pan": -0.2 },
    { "t": 4.35, "type": "step", "on": "grass", "gain": -18, "pitch": 1.4, "pan": 0.1 },
    { "t": 4.4, "type": "sparkle", "dur": 1.6, "gain": -26, "far": 0.4 },
    { "t": 5.6, "type": "chime", "gain": -24, "pitch": 1.5, "far": 0.4 },
    { "t": 5.9, "type": "hum", "dur": 0.7, "gain": -18, "pitch": 2.2 }
  ] }

``````

</details>

<details>
<summary>references/example-person/movie.js</summary>

``````js
'use strict';
/* Example: "an old lighthouse keeper walks home over the dunes". 8 s, 3 shots. Read it for the shape of a film with a person in it, never for its look. */
const V = U;

// 1. MOTION
const walk = RIG.walk({ step: .62, stride: .44, bounce: 1, sway: 1.1, lean: 1.4 });
const T0 = 2.8, T1 = 4.7, END = 8;
const yaw = RIG.keys([[0, 10], [2.8, 12], [4.7, 14], [5.9, 12, 0], [6.6, -5, 0], [8, -3]]), pit = RIG.keys([[0, 3], [5.9, 4], [6.6, -2, 0], [8, -2]]), smile = RIG.keys([[0, .45], [6.4, .45], [7.1, 1, 0], [8, 1]]), brow = RIG.keys([[0, -.2], [6.3, -.2], [6.8, .8, 0], [8, .6]]);
const spring = RIG.springs({ lamp: { p: P => KIT.grip(P.arms[0]), w: 6.2, z: .10, k: .55 } });
function pose(t, sh, raw) {
  const P = walk.kin(t, { look: [yaw(t) * .6, pit(t), 0], handL: [.36, .98 + .012 * Math.sin(t * 5.07), .33], elbowL: [.8, -.6, -.35] });
  P.center = [0, .8, P.rootZ]; if (raw) return P;
  P.lamp = KIT.hang(KIT.grip(P.arms[0]), .5, spring(t, sh).lamp); P.flame = V.pt(P.lamp, [0, -.196, 0]); return P;
}

// 2. LIGHT: his own lamp is the key; what is left of the evening draws the edges
const light = stops => (t, P) => KIT.light('night', { key: { pos: P.flame, on: V.add(P.center, [.08, .35, .22]), stops, flicker: KIT.flicker(t), size: .022 }, sun: { dir: [-.55, .50, -.70] }, fill: 1.5, sky: { horizon: [.052, .066, .098], high: [.012, .022, .046] }, fog: [.05, 1.6, .024, .6], clear: 3 });

KIT.movie({
  pose, 
  shots: [
    { to: T0, cam: (t, P) => { const e = V.sss(-.4, 3.1, t); return { eye: V.add([V.lerp(-2.3, -1.6, e), V.lerp(1.55, .95, e), V.lerp(6.4, 5.7, e)], KIT.drift(t, .010, 1)), at: [.10, V.lerp(1.10, .92, e), P.rootZ], fov: 32, lens: .018, focus: P.head.o }; }, light: light(.2), fit: 1.6 },
    { to: T1, cam: (t, P) => ({ eye: V.add([.55, .16, walk.v * T0 + 1.95 + .25 * (t - T0)], KIT.drift(t, .004, 4)), at: [.02, .20, P.rootZ + .20], fov: 25, lens: .009, focus: [.05, .08, P.rootZ + .25] }), light: light(-.2) },
    { to: END, cam: (t, P) => { const e = V.sss(4.4, 8.6, t), s = P.head.o[0] * .5; return { eye: V.add([V.lerp(-.10, .02, e) + s, 1.30, P.rootZ + V.lerp(2.75, 2.35, e)], KIT.drift(t, .004, 7)), at: [.075 + s, V.lerp(1.17, 1.215, e), P.rootZ + .08], fov: 29, lens: .011, focus: V.pt(P.head, [0, .13, .13]) }; }, light: light(.1), center: P => [0, 1.1, P.rootZ], fit: 1.05, keep: P => [...V.pt(P.head, [0, .13, .15]), .14] }
  ],
  build() {
    // 3. SET
    KIT.ground({ kind: 'sand', prints: t => walk.prints(t), path: .6 });
    KIT.grass({ n: 70000, len: .42, width: .0032, lean: .8, wind: 1.6, area: [-6, 6, -12, 5], skip: (x, z) => Math.abs(x) < .95 + .35 * V.n1(z * .7, 2) || V.n1(x * .9, 5) + V.n1(z * .8, 6) < .15, col: [.06, .062, .030], col2: [.22, .19, .10] });
    KIT.fall({ n: 500, size: .5, vel: [.5, -.02, .1], sway: 1, tint: [1, .85, .65], near: 14 }); // sand on the wind
    KIT.breath([.6, 5.6, 7.2], KIT.mouth());
    // 4. HERO
    KIT.person({
      rig: walk, act: P => ({ blink: RIG.blink(P.t, [1.1, 5.5, 6.45]), smile: smile(P.t), brow: brow(P.t), look: [yaw(P.t) * .5, 0] }),
      face: { age: .95, skin: [.58, .33, .235], nose: 1.12, jaw: 1.02, cheek: .85, blush: .8 }, eyes: { iris: [.07, .12, .17] },
      brows: { size: .95, color: [.42, .40, .37] }, beard: { len: .055, full: .86, curl: .35, color: [.42, .40, .37] }, moustache: { size: .8, droop: .7, color: [.46, .43, .39] }, hair: { len: .07, curl: .5, color: [.42, .40, .37] },
      hat: { kind: 'cap', color: [.035, .060, .100], band: [.030, .050, .085] }, scarf: { color: [.30, .10, .05], stripe: [.42, .36, .27] },
      coat: { belly: .30, len: .30, mat: 'plastic(m,N,s,vec3(.46,.235,.030),.40,.35);m.alb*=1.-.35*smoothstep(.0,.6,n3(o*9.).x);' }, buttons: { n: 4, color: [.40, .28, .14] },
      trousers: { color: [.045, .050, .060] }, boots: { color: [.030, .034, .030], polish: .8, strap: false, dust: [.5, .36, .22] }, hands: { kind: 'mitten', color: [.30, .27, .22], curl: [.9, .3] }
    });
    const lamp = KIT.lantern({ metal: [.62, .58, .52], grime: .3 });
    KIT.update(P => lamp.set(P.lamp, KIT.flicker(P.t)));
  }
});

``````

</details>

<details>
<summary>references/example-person/sound.json</summary>

``````json
{ "duration": 8,
  "events": [
    { "t": 0, "type": "wind", "dur": 8, "gain": -26, "pitch": 0.9 },
    { "t": 0, "type": "sea", "dur": 8, "gain": -32, "far": 0.6 },
    { "t": 0.15, "type": "step", "on": "sand", "gain": -24, "far": 0.4, "pan": 0.1 },
    { "t": 0.77, "type": "step", "on": "sand", "gain": -23, "far": 0.4, "pan": -0.1 },
    { "t": 1.39, "type": "step", "on": "sand", "gain": -22, "far": 0.3, "pan": 0.1 },
    { "t": 2.01, "type": "step", "on": "sand", "gain": -21, "far": 0.3, "pan": -0.1 },
    { "t": 2.63, "type": "step", "on": "sand", "gain": -20, "far": 0.3, "pan": 0.1 },
    { "t": 3.25, "type": "step", "on": "sand", "gain": -8, "pan": -0.2 },
    { "t": 3.87, "type": "step", "on": "sand", "gain": -6, "pan": 0.2 },
    { "t": 4.49, "type": "step", "on": "sand", "gain": -4, "pan": -0.2 },
    { "t": 5.11, "type": "step", "on": "sand", "gain": -18, "pan": 0.1 },
    { "t": 5.6, "type": "breath", "gain": -22 },
    { "t": 6.35, "type": "step", "on": "sand", "gain": -20, "pan": 0.1 },
    { "t": 6.6, "type": "hum", "dur": 0.8, "gain": -18, "pitch": 0.7 },
    { "t": 3.4, "type": "creak", "gain": -24, "pitch": 1.4, "pan": 0.3 },
    { "t": 5.8, "type": "creak", "gain": -24, "pitch": 1.5, "pan": 0.3 }
  ] }

``````

</details>

<details>
<summary>references/kit.md</summary>

``````md
# The film kit

`movie.js` is a plain script (no import). Globals: `KIT` builders, `RIG` motion, `U` maths. Metres and seconds, y up, the hero faces and walks along +z, the camera looks from +z. Character left = +x = screen right. Colours are linear `[r,g,b]`: dark wool `.03`, strong red `[.33,.02,.02]`, skin `[.62,.37,.27]`, white fur `.80`. Nothing above `.9`.

## Skeleton of a film

```js
'use strict';
const walk = RIG.walk({ step: .6 });                       // or RIG.stand({}), or your own motion
const look = RIG.keys([[0, 10], [5, 12], [6, 0, 0]]);      // [time, value, optional slope]
function pose(t, sh, raw) {                                // pure function of t. raw = called by a spring bake: do not call springs then
  const P = walk.kin(t, { look: [look(t), 0, 0] });        // your own points and frames go on P
  P.center = [0, .8, P.rootZ]; return P;                   // P.center = middle of the action: shadows and light aim there
}
KIT.movie({
  pose, fadeOut: 0,
  shots: [
    { to: 2.8,                                             // end time
      cam: (t, P) => ({ eye: [x,y,z], at: [x,y,z], fov: 30, lens: .012, focus: [x,y,z], roll: 0 }),   // lens = aperture radius in m: .004 deep focus, .012 normal, .022 dreamy
      light: (t, P) => KIT.light('night', { key: { pos: P.lamp, on: P.center, stops: 0 } }),
      fit: 1.4,          // half size in m of the area that gets fine shadows: 1.0 face, 1.4 figure, 1.9 group
      passes: 32,        // renders per frame, 24-48
      center: P => [...], keep: P => [x,y,z,r],            // optional: other centre; ball that falling flakes may not cross (the face)
      look: { exposure: 1, saturation: 1.05 } }
  ],
  build() { /* ground, set, hero, KIT.update(...) : runs once */ }
});
```

`KIT.update((P, S) => ...)` runs every sub-frame: place things here. `S.sh` = shot index. Any builder takes `vis: sh => sh !== 1` to exist only in some shots (saves time).
`KIT.drift(t, amount, seed)` hand-held life to add to `eye`. `KIT.flicker(t)` for flames.

## Light

`KIT.light(preset, overrides)`; presets `night` (moon, stars, mist), `golden` (low sun), `overcast` (soft, cold), `studio` (dark sweep, for objects and logos). Override any part:

- `key: { pos, on, stops, color, size, mist, flicker }` the one warm light. `on` = the point it must expose correctly, so distance does not matter: set brightness only with `stops` (+1 = double). `size` .012 flame, .05 lamp, .25 soft window. `mist` .012 shows a glow in the air.
- `sun: { dir, color, size, rim }` dir points towards moon or sun. Keep it behind the hero (z negative) as an edge light.
- `sky: { up, down, horizon, high }`, `fog: [ground mist, its height, haze, swirl]`, `clear` = clean metres before the lens, `disc: [size, brightness, halo, stars]`, `discDir` where the visible moon or sun stands in the picture, `fill` card on the dark side of the face (1 to 2), `eye` catchlight, `look: { exposure, bloom, halation, vignette, saturation, blue, warm, grain }`.

## Motion

- `RIG.walk({ size, step, stride, width, out, bounce, sway, lean, lift, armSwing, t0 })` size 1 = 1.5 m storybook adult, .7 child. step = seconds per step. `walk.v` speed, `walk.steps(a, b)` contact times, `walk.prints(t, n)` for the ground. First left contact at t0 = .15.
- `RIG.stand({ size, width, out })` planted feet, breathing, slow shift of weight.
- `.kin(t, act)` gives `P.pel, P.bel, P.che, P.head` (frames), `P.legs[0 left, 1 right] = { hip, knee, ank, shin, foot }`, `P.arms[i] = { sho, elb, wri, hand }`, `P.rootZ`, `P.ph`. Size 1: hips .56, chest .90, neck joint 1.20, face middle 1.32, eyes 1.34, hat top 1.65.
  `act = { look: [yaw, pitch, roll] degrees, handL / handR: [x, y, z from the root], elbowL / elbowR: direction, twistL / twistR: palm turn in degrees, bendL / bendR, armOut: degrees }`. A wave: `handR: [-.42 + .08 * Math.sin(t * 9), 1.42, .12], elbowR: [-1, -.6, 0], twistR: -80`. Blend a hand in and out with `U.lerp3(rest, target, U.sss(a, b, t))`; hands at rest: `[±.34, .62, .10]`.
- `RIG.quad({ size, step, stride, width, length, gait: 'walk' | 'trot' })` then `q.feet(t)` = hind left, hind right, fore left, fore right, each with `.ank`, `.frame`. Move the body yourself: `z = q.v * t`.
- `RIG.ik(a, c, l1, l2, pole)` middle joint. `RIG.bone(a, b, zhint)` frame at a whose -y runs to b.
- `RIG.springs({ tail: { p: P => point, w: 13, z: .28, k: .8 } })` returns `(t, sh) => ({ tail: [x,y,z] })`, the lag to add to loose things. In pose: `if (!raw) P.o = springs(t, sh)`.
- `RIG.hop(t, t0, duration, height)` = `{ y, squash }`. `RIG.blink(t, [times])`.

## People

`KIT.person({...})` dresses, grooms and poses a whole figure on a rig. Everything is optional except `rig`.

```js
KIT.person({
  rig: walk, pick: P => P, name: 'a',                      // pick: which part of P holds this figure's frames, when there are several people
  act: P => ({ blink, smile: 0..1, brow: -1..1, look: [yaw, pitch] }),        // eyes and face
  face: { age: 0..1, skin, jaw, chin, cheek, nose, brow, ears, neck, earTip: 0..1, blush, lash, lips },       // factors round 1. Young: age 0, nose .65, jaw .9, lash .9. Old: age .9, nose 1.1
  eyes: { r: .0385, iris, irisSize: .475, open: [.425, .262] },               // child: r .045, open [.52, .34]
  brows: { size, color, up }, hair: { len, color, curl, vol, part, fringe }, beard: { len: .04-.22, full, curl, color }, moustache: { size, droop, color },
  hat: { kind: 'cap' | 'floppy' | 'brim', color, band, pom, trim },
  coat: { belly: 0 slim..1 round, wide, len: 0 jumper / .28 coat / .5 robe or dress, flare, color or mat, belt, buckle, sleeve, sleeveMat },
  trousers: { color, full }, boots: { color, tall: .16 shoe / .30 boot, strap, polish, dust: [r,g,b], dustAmount }, hands: { kind: 'mitten' | 'glove' | 'bare', color, curl: [left, right] },
  scarf: { color, stripe, tail: 0..1 }, collar, cuffs, hem, placket, bootTops: colour of a fur trim, buttons: { n, color }
})
```
`KIT.grip(P.arms[0])` = where a closed hand holds (curl .9). `KIT.hang(point, yaw, spring)` = hanging frame. `KIT.lantern({ metal, grime, size })` then `.set(frame, KIT.flicker(t))`, its flame is `U.pt(frame, [0, -.196, 0])`: use that for `key.pos`. `KIT.breath([times], KIT.mouth())` in the cold.
The pieces also work alone on any creature: `KIT.face`, `KIT.beardLocks`, `KIT.hairLocks`, `KIT.browLocks`, `KIT.moustacheLocks`, `KIT.groom`, `KIT.coat`, `KIT.boots`, `KIT.hands`, `KIT.hat`; read `engine/people.js` for their options.

## Sculpted parts

```js
const body = KIT.part('body', {
  box: [[x0,y0,z0],[x1,y1,z1]], h: .0025,                  // must contain the shape with a margin. h = detail: about size / 150
  map: `vec4 map(vec3 p){ float d=ell(p,vec3(0.),vec3(.2,.15,.18)); d=smin(d,sph(p,vec3(0.,.2,0.),.1),.05); return vec4(d, mask1, mask2, mask3); }`,
  mat: `skin(m,N,s,mix(vec3(.6,.4,.3),vec3(.3),x.x),.3);`,  // x.x x.y x.z = the masks, o = rest position, s.n rest normal
  bones: [[0,0,0],[0,.1,0]], weights: 'w[1]=smoothstep(0.,.14,p.y);w[0]=1.-w[1];', // optional soft joints: points in rest space
  deform: 'vec3 deform(vec3 p){return p;}', uniforms: { k: 0 }, glsl: 'helpers', world: true /* scenery */, open: true /* hole wanted */ });
body.at(frame, scale); body.pose([frame, frame]); body.U.k = 1;            // scale: number or [x,y,z]
```
Shapes: `sph(p,c,r) ell(p,c,radii) cap(p,a,b,r) cone(p,a,b,r1,r2) rbox(p,half,round)`, 2D `box2(p,half,round)`; `smin(a,b,k)` melts together, `smax(a,-b,k)` carves; `q.xy*=r2(angle)` turns; `n3l(p*f,0.)` noise in -1..1; mirror with `vec3 q=vec3(sqrt(p.x*p.x+1e-4),p.yz);`. Frames: `{ o, x, y, z }`.

Materials (put one or more calls in `mat`; several with masks and `if`): `skin(m,N,s,col,blush) felt(m,N,s,col) wool(m,N,s,col)` (wool needs tube, coat or surface) `knitY(m,N,s,col,vec2 axis,radius,stitch) leather(m,N,s,col,wear,polish) metal(m,N,s,f0,rough,grime) plastic(m,N,s,col,rough,coat) clay(m,N,s,col) wax(m,N,s,col,thru) wood(m,N,s,col,axis) bark(m,N,s,col) stone(m,N,s,col) snowy(m,N,s)`, then `dust(m,N,s,col,amount)` for snow or dust settled on top. Also `m.alb*=`, `m.rough=`, `m.emit+=vec3(...)` for things that glow. Metal f0: brass .86,.60,.255 gold 1,.71,.29 steel .56,.57,.58 copper .95,.64,.54. For things much bigger or smaller than a head set `detail` (2 = twice as fine).

- `KIT.eyes({ c: [x,y,z] left centre, r, yaw, iris, irisSize, pupil, slit, open: [up, low], tilt, on: () => body })` real eyes with lids. In the part: `glsl: E.glsl`, in map `float lid; d=lids(d,p,lid);`, `glsl+= E.head`, `deform: E.head + 'vec3 deform(vec3 p){return blink(p);}'`, `uniforms: { eyeK: [0,0,0,0] }`. Then `E.set(headFrame, { blink, squint, look: [yaw, pitch] })`. See the creature example.
- `KIT.fur(part, { n: 120000, len: .03 or (p, masks, normal) => metres, color: 'vec3(...)' GLSL of p x t r, comb: 'vec3(0.,-1.,0.)', lay: 0 up..1 flat, clump, curl, droop, width })`. Bald where len is 0: eyes, nose, mouth, paw pads. `part.fur.sway(offset)`.
- `KIT.locks(name, [{ p: points root to tip, n: outward, r: radius, cnt: 400 }], { color, frame: P => frame })` combed hair: manes, tails, plumes, tassels.
- `KIT.tube(name, { rad: [top..bottom], mat, cap: true })` `.set(hip, knee, ankle)` limb that creases at the joint. `cap` closes the ends: use it for bare legs and arms, and overlap it with a foot.
- `KIT.sock(name, { mat, folds })` `.set([[x,y,z,r] x 7], hint)` tapering tube: tails, trunks, ears, tentacles.
- `KIT.trim(name, { at: (P, u) => ({ c, n, b }), closed, rN, rB, fur, per, color, mat })` a fur trim or scarf round anything.
- `KIT.surface(name, { surf: 'vec3 surf(vec2 uv){...}', grid, uv: [metres], mat, uniforms })` flags, sails, wings, blankets, leaves. Move it with uniforms and `uTim.x` (seconds).
- `KIT.mesh(name, m => { m.turn([[r,y]...]); m.lathe([[r,y]...]); m.pipe([[x,y,z]...], r); m.box(c, half); m.ring(r, y, thickness) }, { mat, glass: true, tint })` turned, bent and glass things. `turn` is a smooth profile, `lathe` keeps corners. Profiles run in one direction. `.at(frame)`.
- `KIT.flame({ h })` `.set(base, 1)`. `KIT.glow({ color, r })` `.set(point, 1)` firefly, bulb, star. Both only look bright: put `key.pos` there to make them light the scene.
- `KIT.glyph('logo', 'TEXT' or (ctx, w, h) => draw black on white, { font })` gives `L.glsl` and `logo(p.xy)` = distance, 1 unit wide, `L.aspect` tall. Extrude: `float d=logo(p.xy/W)*W; d=smax(d,abs(p.z)-.05,.012);`
- `KIT.scatter(name, { map, box, mat }, [{ p, s, yaw }])` many copies of one sculpt: rocks, mushrooms, flowers, fence posts.

## World

- `KIT.ground({ kind: 'snow' | 'sand' | 'dirt' | 'moss' | 'floor' | 'paper', prints: t => walk.prints(t), path: .55 flat half width, hills, col, col2, depth, mat })`. Build it first. `KIT.heights([[x,z]...])` = ground height. Soles rest at y 0; the snow surface is .06 higher, so things standing on it go at `y = .05`.
- `KIT.pines({ snow: true, forest: true, lane: 2.2, area: [x0,x1,z0,z1], trees: [{ x, z, H }], seed })`
- `KIT.grass({ n, len, width, area, col, col2, lean, wind, skip: (x, z) => bool })`
- `KIT.fall({ n, size, vel, sway, tint, glow, near })` snow by default; pollen, ash, petals, embers (`glow` 2, warm tint, vel up).
- `KIT.stepPuffs(t => walk.prints(t, 2), { amount, grains, color })` powder at each step. `KIT.sparkle({})` glitter on snow. `KIT.puffs((P, S, add) => add([x,y,z], radius, alpha, seed 0..1))` smoke, steam, clouds.

## Sound types (sound.json: `{ "duration": 8, "events": [{ "t", "type", "gain" dB, "pan", "pitch", "dur", "far" 0..1, "on" }] }`)

`step` (`on`: snow sand grass gravel wood stone), `thump boom whoosh riser chime sparkle pop click creak rustle breath hum note splash bird owl`, beds that fill `dur`: `wind room fire sea night`. Close contact -8, hero sounds -14, far steps -22, beds -26 to -38. `hum` is a friendly voice without words.

## Maths

`U.add sub mul mad(a,b,k) dot cross len norm lerp3 lerp clamp ss sss (smooth steps: from, to, x) n1(x, seed) rng(seed) D (radians per degree) euler(yaw, pitch, roll) rotX rotY rotZ at(origin, frame) pt(frame, point) dir compose(a, b) inv I() curve crv aim nlerp`.

``````

</details>

<details>
<summary>scripts/film.mjs</summary>

``````mjs
// The camera department. Works on the folder this file is in, from any current directory.
const HELP = `node film.mjs doctor                       is everything installed? how fast is this computer?
node film.mjs preview 0.5 2 4.5             frames at these seconds (half size) + preview/sheet.png
node film.mjs full 2.5 [t ...]              full 1080x1920 PNG at final quality
node film.mjs crop x y w h 2.5 [t ...]      enlarged detail, x y w h in the 1080x1920 frame
node film.mjs strip 0 1.2 [0.1]             a sheet of frames from..to every step seconds, to judge motion
node film.mjs orbit 0 40 90 180 --t 1 --at 0,1,0 --dist 2.5 [--pitch 10] [--fov 26] [--dark]
                                            walk round the model in studio light
node film.mjs check                         same picture in any order? render time? warnings?
node film.mjs look [name.mp4]                a sheet of 12 frames from the finished MP4
node film.mjs export [name.mp4]             every frame at 60 fps, plus sound.json if it exists.
                                            Interrupted? Run it again: it goes on where it stopped`;
import { spawn, spawnSync } from 'node:child_process'; import { createHash } from 'node:crypto';
import fs from 'node:fs'; import path from 'node:path'; import os from 'node:os'; import { fileURLToPath, pathToFileURL } from 'node:url';
const DIR = path.dirname(fileURLToPath(import.meta.url)), PV = path.join(DIR, 'preview'), sleep = ms => new Promise(r => setTimeout(r, ms)), W = 1080, H = 1920, FPS = 60;
const die = m => { console.error(m); process.exit(1); };
if (typeof WebSocket === 'undefined') die(`Node ${process.version} is too old. Install Node 22 or newer from https://nodejs.org, open a new terminal and try again.`);

function findChrome() {
  const env = process.env.MOVIE_CHROME || process.env.CHROME_PATH; if (env) { if (fs.existsSync(env)) return env; die(`MOVIE_CHROME points to a file that does not exist: ${env}`); }
  const L = [], h = os.homedir();
  if (process.platform === 'darwin') for (const b of ['/Applications', path.join(h, 'Applications')]) for (const n of ['Google Chrome', 'Chromium', 'Microsoft Edge', 'Brave Browser', 'Google Chrome Canary']) L.push(`${b}/${n}.app/Contents/MacOS/${n}`);
  else if (process.platform === 'win32') for (const b of [process.env.PROGRAMFILES, process.env['PROGRAMFILES(X86)'], process.env.LOCALAPPDATA]) { if (b) for (const n of ['Google\\Chrome\\Application\\chrome.exe', 'Chromium\\Application\\chrome.exe', 'Microsoft\\Edge\\Application\\msedge.exe', 'BraveSoftware\\Brave-Browser\\Application\\brave.exe']) L.push(path.join(b, n)); }
  else { for (const n of ['google-chrome', 'google-chrome-stable', 'chromium', 'chromium-browser', 'microsoft-edge', 'brave-browser']) for (const b of (process.env.PATH || '').split(':')) if (b) L.push(path.join(b, n)); L.push('/opt/google/chrome/chrome', '/snap/bin/chromium'); }
  return L.find(p => fs.existsSync(p)) || null;
}
const FF = process.env.FFMPEG_PATH || 'ffmpeg', hasFF = () => spawnSync(FF, ['-version'], { stdio: 'ignore' }).status === 0;
const how = { darwin: ['https://www.google.com/chrome', 'brew install ffmpeg'], win32: ['https://www.google.com/chrome', 'winget install Gyan.FFmpeg'] }[process.platform] || ['your package manager (chromium) or https://www.google.com/chrome', 'sudo apt install ffmpeg'];
const NOCHROME = `No Chrome, Chromium or Edge found. Install one from ${how[0]}, or set MOVIE_CHROME to the full path of the browser program.`, NOFF = `ffmpeg was not found. Install it with: ${how[1]}   then open a new terminal. Or set FFMPEG_PATH to the program file.`;
const needFF = () => { if (!hasFF()) die(NOFF); };
const ff = a => new Promise((res, rej) => { const p = spawn(FF, ['-v', 'error', '-y', ...a], { stdio: ['ignore', 'inherit', 'inherit'] }); p.on('error', rej); p.on('close', c => c ? rej(new Error('ffmpeg stopped with code ' + c)) : res()); });

async function open(scale, page) {
  const chrome = findChrome(); if (!chrome) die(NOCHROME); const ud = fs.mkdtempSync(path.join(os.tmpdir(), 'movie-director-'));
  const args = ['--headless=new', '--remote-debugging-port=0', `--user-data-dir=${ud}`, '--no-first-run', '--no-default-browser-check', '--disable-extensions', '--mute-audio', '--hide-scrollbars', '--window-size=1080,1920', '--force-device-scale-factor=1', '--disable-background-timer-throttling', 'about:blank'];
  const ch = spawn(chrome, args, { stdio: 'ignore' }); let dead = false; ch.on('error', () => { dead = true; }); ch.on('exit', () => { dead = true; });
  const close = async () => { try { ch.kill('SIGKILL'); } catch { } await sleep(300); try { fs.rmSync(ud, { recursive: true, force: true, maxRetries: 5, retryDelay: 200 }); } catch { } }; const bail = async m => { await close(); die(m); };
  for (const s of ['SIGINT', 'SIGTERM', 'SIGHUP']) process.once(s, () => { try { ch.kill('SIGKILL'); } catch { } process.exit(130); });
  const pf = path.join(ud, 'DevToolsActivePort'); let port, tgt; for (let i = 0; i < 300 && !port && !dead; i++) { await sleep(100); if (fs.existsSync(pf)) port = fs.readFileSync(pf, 'utf8').split('\n')[0]; }
  for (let i = 0; i < 100 && port && !tgt; i++) { await sleep(100); try { tgt = (await (await fetch(`http://127.0.0.1:${port}/json/list`)).json()).find(x => x.type === 'page'); } catch { } }
  if (!tgt) await bail(`The browser did not start (${chrome}). Close it completely and try again, or set MOVIE_CHROME to another one.`);
  const ws = new WebSocket(tgt.webSocketDebuggerUrl); await new Promise((r, j) => { ws.onopen = r; ws.onerror = () => j(new Error('cannot talk to the browser')); });
  let id = 0; const pend = new Map(), evs = []; ws.onmessage = m => { const d = JSON.parse(m.data); if (d.id) { const p = pend.get(d.id); pend.delete(d.id); d.error ? p.rej(new Error(d.error.message)) : p.res(d.result); } else evs.push(d); };
  ws.onclose = () => { for (const p of pend.values()) p.rej(new Error('The browser closed while drawing. The graphics card probably ran out of time or memory: use fewer strands or passes.')); };
  const send = (method, params = {}) => new Promise((res, rej) => { const i = ++id; pend.set(i, { res, rej }); ws.send(JSON.stringify({ id: i, method, params })); });
  await send('Emulation.setDeviceMetricsOverride', { width: W, height: H, deviceScaleFactor: scale, mobile: false }); await send('Page.enable'); await send('Runtime.enable');
  const errs = () => { const o = []; for (const e of evs.splice(0)) { if (e.method === 'Runtime.consoleAPICalled' && ['error', 'warning'].includes(e.params.type)) o.push(e.params.args.map(a => a.value ?? a.description ?? '').join(' ').slice(0, 1800)); if (e.method === 'Runtime.exceptionThrown') { const x = e.params.exceptionDetails; o.push(`PAGE ERROR ${x.exception?.description || x.text} ${x.url ? path.basename(x.url) + ':' + (x.lineNumber + 1) : ''}`.slice(0, 1200)); } } return [...new Set(o)]; };
  const ev = async x => { const r = await send('Runtime.evaluate', { expression: x, awaitPromise: true, returnByValue: true }); if (r.exceptionDetails) throw new Error((r.exceptionDetails.exception?.description || r.exceptionDetails.text).slice(0, 1800)); return r.result.value; };
  const b = { ev, close, errs, shot: async () => { // read in pieces: the WebSocket of newer Node versions drops messages over 4 MB
    if (scale < 1) return Buffer.from((await send('Page.captureScreenshot', { format: 'png', optimizeForSpeed: false })).data, 'base64');
    const n = await ev(`(window.__shot=document.querySelector('canvas').toDataURL('image/png').slice(22)).length`), L = []; for (let i = 0; i < n; i += 3e6) L.push(await ev(`window.__shot.slice(${i},${i + 3e6})`)); return Buffer.from(L.join(''), 'base64'); } };
  if (page === false) return b;
  if (!fs.existsSync(path.join(DIR, 'movie.js'))) await bail('There is no movie.js in this folder yet.');
  await send('Page.navigate', { url: pathToFileURL(path.join(DIR, 'index.html')).href }); let up = false; for (let i = 0; i < 1800 && !up; i++) { await sleep(100); try { up = await ev('!!window.FILM && document.readyState==="complete"'); } catch { } if (!up && evs.some(e => e.method === 'Runtime.exceptionThrown')) break; }
  const E = errs(); for (const l of E) console.log(l); const info = up ? await ev('window.FILM') : null; if (!info) await bail('The film did not load. See the messages above.'); if (info.error) await bail('The film could not be built: ' + info.error.slice(0, 1500));
  b.info = info; b.at = async (t, o) => { await ev(`window.renderAt(${t},${JSON.stringify(o || {})})`); for (const l of errs()) console.log(l); }; return b;
}
const slow = g => /swiftshader|llvmpipe|software|basic render/i.test(g || '');
async function sheet(files, out, cols, w) { needFF(); const n = files.length, c = Math.min(n, cols); await ff([...files.flatMap(f => ['-i', f]), '-filter_complex', files.map((_, i) => `[${i}]scale=${w}:-2[s${i}]`).join(';') + ';' + files.map((_, i) => `[s${i}]`).join('') + `concat=n=${n}:v=1,tile=${c}x${Math.ceil(n / c)}:padding=4`, '-frames:v', '1', out]); console.log(out); }
const nm = t => (+t).toFixed(2);

const argv = process.argv.slice(2), mode = argv.shift(), opt = {}, a = []; for (let i = 0; i < argv.length; i++) { if (argv[i].startsWith('--')) { const k = argv[i].slice(2); if (['dark'].includes(k)) opt[k] = true; else opt[k] = argv[++i]; } else a.push(argv[i]); }
const nums = L => { if (!L.length || L.some(x => !Number.isFinite(+x))) die(HELP); return L.map(Number); };
let b;
try {
  if (mode === 'export') {
    const name = a[0] ?? (path.basename(DIR) + '.mp4');
    if (a.length > 1 || !/^[a-z0-9][a-z0-9._-]*[.]mp4$/i.test(name)) die('Use a film-local filename such as cut-02.mp4');
    if (fs.existsSync(path.join(DIR, name))) die('Output exists. Choose a new filename such as cut-02.mp4');
  }
  if (mode === 'doctor') {
    const c = findChrome(), f = hasFF(); console.log(`Node    ${process.version}  ok`); console.log(c ? `Browser ${c}  ok` : NOCHROME); console.log(f ? 'ffmpeg  ok' : NOFF); if (!c || !f) process.exit(1);
    b = await open(1, false); const r = await b.ev(`(()=>{const c=document.createElement('canvas'),g=c.getContext('webgl2');if(!g)return null;const e=g.getExtension('WEBGL_debug_renderer_info');return{gpu:e?g.getParameter(e.UNMASKED_RENDERER_WEBGL):'unknown',f:!!g.getExtension('EXT_color_buffer_float')&&!!g.getExtension('EXT_float_blend')&&!!g.getExtension('OES_texture_float_linear')}})()`);
    if (!r || !r.f) { console.log('This browser has no WebGL2 with float textures. Update the graphics driver or try another browser (MOVIE_CHROME).'); process.exitCode = 1; } else { console.log(`Graphics ${r.gpu}${slow(r.gpu) ? '  WARNING: no graphics card in use, rendering will take many hours' : '  ok'}`); }
  } else if (mode === 'preview' || mode === 'full') {
    const T = nums(a); fs.mkdirSync(PV, { recursive: true }); b = await open(mode === 'full' ? 1 : .5); const L = []; for (const t of T) { await b.at(t, opt.passes ? { passes: +opt.passes } : {}); const f = path.join(PV, `${mode === 'full' ? 'full_' : 't'}${nm(t)}.png`); fs.writeFileSync(f, await b.shot()); console.log(f); L.push(f); } if (mode === 'preview' && L.length > 1) await sheet(L, path.join(PV, 'sheet.png'), 5, 400);
  } else if (mode === 'crop') {
    const [x, y, w, h, ...T] = nums(a); if (!T.length) die(HELP); needFF(); fs.mkdirSync(PV, { recursive: true }); b = await open(1); for (const t of T) { await b.at(t); const tmp = path.join(PV, `_c${process.pid}.png`), f = path.join(PV, `crop_${nm(t)}_${x}_${y}.png`); fs.writeFileSync(tmp, await b.shot()); await ff(['-i', tmp, '-vf', `crop=${w}:${h}:${x}:${y},scale='if(gt(iw,ih),1100,-2)':'if(gt(iw,ih),-2,1100)':flags=lanczos`, f]); fs.unlinkSync(tmp); console.log(f); }
  } else if (mode === 'strip') {
    const [s, e, st = .1] = nums(a); if (e === undefined) die(HELP); fs.mkdirSync(PV, { recursive: true }); const o = { passes: +(opt.passes || 9) }; b = await open(.34); const L = []; for (let t = s; t <= e + 1e-6 && L.length < 40; t += st) { await b.at(t, o); const f = path.join(PV, `_s${process.pid}_${L.length}.png`); fs.writeFileSync(f, await b.shot()); L.push(f); } await sheet(L, path.join(PV, `strip_${nm(s)}_${nm(e)}.png`), Math.min(8, Math.max(5, Math.ceil(L.length / 2))), 260); L.forEach(f => fs.unlinkSync(f));
  } else if (mode === 'orbit') {
    const Y = a.length ? nums(a) : [0, 45, 90, 180], o = { studio: !opt.dark, pitch: +(opt.pitch || 8), fov: +(opt.fov || 26), dist: +(opt.dist || 3) }; if (opt.at) o.at = opt.at.split(',').map(Number); fs.mkdirSync(PV, { recursive: true }); b = await open(Y.length > 1 ? .5 : .75); const L = []; for (const y of Y) { await b.at(+(opt.t || 0), { passes: 20, orbit: { ...o, yaw: y } }); const f = path.join(PV, `orbit_${y}.png`); fs.writeFileSync(f, await b.shot()); console.log(f); L.push(f); } if (L.length > 1) await sheet(L, path.join(PV, 'orbit.png'), 4, 480);
  } else if (mode === 'check') {
    b = await open(1); const I = b.info, hash = `(()=>{const g=G.gl,p=new Uint8Array(1080*1920*4);g.bindFramebuffer(g.FRAMEBUFFER,null);g.readPixels(0,0,1080,1920,g.RGBA,g.UNSIGNED_BYTE,p);let h=2166136261;for(let i=0;i<p.length;i+=1)h=Math.imul(h^p[i],16777619);return h>>>0})()`, T = I.shots.map(([s, e]) => +((s + e) / 2).toFixed(3)), H1 = [], ms = []; for (const t of T) { await b.at(t); const q = performance.now(); await b.at(t + 1 / 60); await b.at(t); ms.push((performance.now() - q) / 2); H1.push(await b.ev(hash)); } let same = true; for (let i = T.length - 1; i >= 0; i--) { await b.at(I.dur * .37); await b.at(T[i]); if (await b.ev(hash) !== H1[i]) { same = false; console.log(`NOT DETERMINISTIC at ${T[i]} s: something depends on what was drawn before`); } }
    if (!same) process.exitCode = 1; console.log(same ? 'Same picture every time: ok' : 'Fix this before exporting.'); let tot = 0; I.shots.forEach(([s, e], i) => { tot += (e - s) * FPS * (ms[i] + 130) / 1000; console.log(`shot ${i + 1}  ${s}-${e} s   ${(ms[i] / 1000).toFixed(2)} s per frame`); }); console.log(`Whole film ${I.dur} s, export about ${Math.ceil(tot / 60)} minutes on ${I.gpu}`); for (const w of I.warns) console.log('warning: ' + w);
  } else if (mode === 'look') {
    needFF(); const f = path.resolve(DIR, a[0] || path.basename(DIR) + '.mp4'); if (!fs.existsSync(f)) die(`There is no ${path.basename(f)} yet. Run export first.`); const r = spawnSync(FF, ['-i', f], { encoding: 'utf8' }).stderr.match(/Duration: (\d+):(\d+):([\d.]+)/), d = r ? +r[1] * 3600 + +r[2] * 60 + +r[3] : 8; fs.mkdirSync(PV, { recursive: true }); const o = path.join(PV, 'final.png'); await ff(['-i', f, '-vf', `fps=${12 / d},scale=300:-2,tile=6x2:padding=4`, '-frames:v', '1', o]); console.log(o);
  } else if (mode === 'export') {
    needFF(); const h = createHash('sha1'); for (const f of ['movie.js', 'index.html', ...fs.readdirSync(path.join(DIR, 'engine')).sort().map(x => 'engine/' + x)]) h.update(fs.readFileSync(path.join(DIR, f))); // pieces of one second are kept, so an interrupted export goes on where it stopped
    const key = h.digest('hex').slice(0, 10), SD = path.join(DIR, '_export'), seg = i => path.join(SD, `${key}_${String(i).padStart(3, '0')}.mp4`), out = path.resolve(DIR, a[0] || path.basename(DIR) + '.mp4'), tmp = path.join(SD, 'picture.mp4'); fs.mkdirSync(SD, { recursive: true }); 
    b = await open(1); const I = b.info, n = Math.round(I.dur * FPS), ns = Math.ceil(n / FPS); if (slow(I.gpu)) console.log('Warning: no graphics card in use, this will be very slow.');
    const t0 = Date.now(); let drawn = 0, left = 0; for (let k = 0; k < ns; k++) if (!fs.existsSync(seg(k))) left += Math.min(FPS, n - k * FPS); if (left < n) console.log(`${n - left}/${n} frames are already done, going on from there`); const todo = left;
    for (let k = 0; k < ns; k++) {
      if (fs.existsSync(seg(k))) continue; const part = path.join(SD, `${key}_part.mp4`), p = spawn(FF, ['-v', 'error', '-y', '-f', 'image2pipe', '-c:v', 'png', '-framerate', String(FPS), '-i', '-', '-vf', 'scale=in_range=pc:out_range=tv:out_color_matrix=bt709,format=yuv420p', '-c:v', 'libx264', '-preset', 'slow', '-crf', '17', '-maxrate', '40M', '-bufsize', '80M', '-colorspace', 'bt709', '-color_primaries', 'bt709', '-color_trc', 'bt709', part], { stdio: ['pipe', 'inherit', 'inherit'] }); let bad = false; const done = new Promise(r => { p.on('error', () => { bad = true; r(); }); p.on('close', c => { if (c) bad = true; r(); }); }); p.stdin.on('error', () => { bad = true; });
      for (let i = k * FPS; i < Math.min(n, (k + 1) * FPS); i++) { if (bad) break; await b.at((i + .001) / FPS); if (!p.stdin.write(await b.shot())) await Promise.race([new Promise(r => p.stdin.once('drain', r)), done]); drawn++; } p.stdin.end(); await done; if (bad) throw new Error('ffmpeg stopped early (it needs the libx264 encoder)'); fs.renameSync(part, seg(k)); console.log(`${n - todo + drawn}/${n} frames, about ${Math.ceil((Date.now() - t0) / drawn * (todo - drawn) / 60000)} min left`);
    }
    fs.writeFileSync(path.join(SD, `${key}_list.txt`), Array.from({ length: ns }, (_, k) => `file '${path.basename(seg(k))}'`).join('\n')); await ff(['-f', 'concat', '-safe', '0', '-i', path.join(SD, `${key}_list.txt`), '-c', 'copy', '-movflags', '+faststart', tmp]);
    const sj = path.join(DIR, 'sound.json'); if (fs.existsSync(sj)) { const wav = path.join(SD, `${key}_sound.wav`), r = spawnSync(process.execPath, [path.join(DIR, 'sound.mjs'), wav, String(I.dur)], { stdio: 'inherit' }); if (r.status) { fs.copyFileSync(tmp, out, fs.constants.COPYFILE_EXCL); console.log('sound.json could not be used, the film is silent'); } else { await ff(['-i', tmp, '-i', wav, '-c:v', 'copy', '-c:a', 'aac', '-b:a', '256k', '-shortest', '-movflags', '+faststart', path.join(SD, 'mix.mp4')]); fs.copyFileSync(path.join(SD, 'mix.mp4'), out, fs.constants.COPYFILE_EXCL); fs.unlinkSync(wav); } } else { fs.copyFileSync(tmp, out, fs.constants.COPYFILE_EXCL); console.log('No sound.json: the film is silent'); }
    console.log(`Done: ${out}`);
  } else console.log(HELP);
} catch (e) { console.error(String(e.message || e)); process.exitCode = 1; } finally { if (b) await b.close(); }
process.exit(process.exitCode || 0);

``````

</details>

<details>
<summary>scripts/new.mjs</summary>

``````mjs
// node new.mjs <film-name>   makes a folder with the film kit in the current directory
import fs from 'node:fs'; import path from 'node:path'; import { fileURLToPath } from 'node:url';
const here = path.dirname(fileURLToPath(import.meta.url)), kit = path.join(here, '..', 'kit');
const name = (process.argv[2] || 'my-film').toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '') || 'my-film';
let dir = path.resolve(name), n = 2; while (fs.existsSync(dir)) dir = path.resolve(`${name}-${n++}`);
fs.cpSync(kit, dir, { recursive: true }); for (const f of ['film.mjs', 'sound.mjs']) fs.copyFileSync(path.join(here, f), path.join(dir, f));
console.log(`Film folder: ${dir}`);
console.log(`Write SHOT_SHEET.md, then movie.js and sound.json there. Then run, from the current directory:\n  node ${path.basename(dir)}/film.mjs doctor`);

``````

</details>

<details>
<summary>scripts/sound.mjs</summary>

``````mjs
// node sound.mjs out.wav [seconds]   makes the sound track from sound.json. Every sound is computed here, no samples.
import fs from 'node:fs'; import path from 'node:path'; import { fileURLToPath } from 'node:url';
const DIR = path.dirname(fileURLToPath(import.meta.url)), SR = 48000, TAU = Math.PI * 2, J = JSON.parse(fs.readFileSync(path.join(DIR, 'sound.json'), 'utf8'));
const ev = Array.isArray(J) ? J : J.events, dur = +(process.argv[3] || J.duration || Math.max(...ev.map(e => e.t + (e.dur || 1)))), N = Math.round(dur * SR), L = new Float64Array(N), R = new Float64Array(N), VL = new Float64Array(N), VR = new Float64Array(N);
let seed = 1; const rnd = () => { seed = (Math.imul(seed, 1664525) + 1013904223) >>> 0; return seed / 4294967296; }, ns = () => rnd() * 2 - 1, cl = (x, a, b) => Math.min(b, Math.max(a, x)), ss = (a, b, x) => { x = cl((x - a) / (b - a), 0, 1); return x * x * (3 - 2 * x); };
const bp = (f0, q) => { let s1 = 0, s2 = 0; return (x, f) => { const g = Math.tan(Math.PI * cl(f || f0, 20, 20000) / SR), k = 1 / q, a = 1 / (1 + g * (g + k)), v3 = x - s2, v1 = a * s1 + a * g * v3, v2 = s2 + g * v1; s1 = 2 * v1 - s1; s2 = 2 * v2 - s2; return [v2, k * v1, x - k * v1 - v2]; }; }; // state variable filter: low, band, high
const n1 = s => { const v = Array.from({ length: 4096 }, ns); return x => { const i = Math.floor(x), f = x - i, w = f * f * (3 - 2 * f); return v[i & 4095] * (1 - w) + v[(i + 1) & 4095] * w; }; };
// each maker gets the event and returns [seconds, sample(t) -> mono]
const T = {
  step(e) { const p = e.pitch || 1, m = e.on || 'snow', A = bp(1, 1.1), B = bp(1, .8), gr = Array.from({ length: m === 'snow' ? 70 : m === 'gravel' ? 45 : 16 }, () => [Math.pow(rnd(), 1.3) * .22, .002 + rnd() * .007, .3 + rnd()]), hz = { snow: 2300, sand: 2700, dirt: 1300, gravel: 3200, grass: 4200, wood: 900, stone: 1700 }[m] || 2000; return [.55, t => { let g = 0; for (const [a, d, k] of gr) if (t > a && t < a + d * 6) g += k * Math.exp(-(t - a) / d); const body = Math.sin(TAU * (62 * p) * t + 1.8 * Math.exp(-t * 30)) * Math.exp(-t * 26) * ss(0, .004, t) * (m === 'snow' ? .5 : .8), nz = ns(), c = A(nz * g * .30, hz * p * (1 + .25 * Math.sin(t * 60)))[1], sq = m === 'snow' ? Math.sin(TAU * (540 + 260 * t) * p * t) * .035 * ss(.08, .13, t) * ss(.24, .15, t) * (.5 + .5 * Math.sin(t * 480)) : 0, tail = B(nz, 5200)[2] * .035 * ss(.05, .12, t) * Math.exp(-t * 9); return body + c * 1.6 + sq + tail; }]; },
  thump(e) { const p = e.pitch || 1, F = bp(300, .7); return [.8, t => Math.sin(TAU * (48 * p * t + 3.2 * (1 - Math.exp(-t * 26)) * p)) * Math.exp(-t * 8) * ss(0, .003, t) + F(ns(), 500)[0] * .4 * Math.exp(-t * 40)]; },
  boom(e) { const p = e.pitch || 1, F = bp(120, .7); return [3, t => Math.tanh(1.6 * Math.sin(TAU * (36 * p * t + 5 * (1 - Math.exp(-t * 12)))) * Math.exp(-t * 1.7)) * ss(0, .006, t) + F(ns(), 220)[0] * .7 * Math.exp(-t * 3)]; },
  whoosh(e) { const d = e.dur || .7, p = e.pitch || 1, F = bp(1, 1.3), G = bp(1, .7); return [d, t => { const u = t / d, k = Math.pow(Math.sin(Math.PI * Math.pow(u, .8)), 2); return (F(ns(), (260 + 1700 * k) * p)[1] * 1.1 + G(ns(), 500 * p)[0] * .35) * k; }]; },
  riser(e) { const d = e.dur || 1.5, F = bp(1, 2.5); let ph = 0; return [d, t => { const u = t / d; ph += (110 + 330 * u * u) * (e.pitch || 1) / SR; return (F(ns(), 300 + 4200 * u * u)[1] * .8 + .25 * Math.sin(TAU * ph)) * u * u * ss(1, .985, u); }]; },
  chime(e) { const f = 880 * (e.pitch || 1); return [e.dur || 2.6, t => ss(0, .002, t) * [[1, 1, 2.2], [2.756, .5, 3.6], [5.404, .28, 6], [8.93, .12, 9]].reduce((s, [r, a, k]) => s + a * Math.sin(TAU * f * r * t) * Math.exp(-t * k), 0) * .45]; },
  sparkle(e) { const d = e.dur || 1.4, L_ = Array.from({ length: Math.round(d * 16) }, () => [rnd() * d * .8, 2200 * Math.pow(2, [0, 2, 4, 7, 9, 12, 14][Math.floor(rnd() * 7)] / 12), .3 + .7 * rnd()]); return [d + .8, t => { let s = 0; for (const [a, f, k] of L_) if (t > a && t < a + .7) s += k * Math.sin(TAU * f * (e.pitch || 1) * (t - a)) * Math.exp(-(t - a) * 9) * ss(0, .002, t - a); return s * .14; }]; },
  pop(e) { const p = e.pitch || 1; return [.16, t => Math.sin(TAU * (420 * p * t + 900 * p * t * t)) * Math.exp(-t * 34) * ss(0, .002, t)]; },
  click(e) { const F = bp(1, 2); return [.07, t => (F(ns(), 3200 * (e.pitch || 1))[1] * 1.2 + .4 * Math.sin(TAU * 1700 * (e.pitch || 1) * t)) * Math.exp(-t * 130)]; },
  creak(e) { const d = e.dur || .5, F = bp(1, 7), G = bp(1, 5), w = n1(); return [d, t => { const r = 70 + 60 * w(t * 5), x = Math.pow(Math.abs(Math.sin(Math.PI * r * t)), 24) * (.6 + .4 * ns()); return (F(x, 780 * (e.pitch || 1) * (1 + .12 * w(t * 7 + 9)))[1] + G(x, 1650 * (e.pitch || 1))[1] * .6) * Math.sin(Math.PI * t / d) * 1.5; }]; },
  rustle(e) { const d = e.dur || .5, F = bp(1, .8), w = n1(); return [d, t => F(ns(), 3000 * (e.pitch || 1))[1] * Math.pow(Math.max(0, w(t * 22) * .7 + .35), 1.6) * Math.sin(Math.PI * t / d) * .8]; },
  breath(e) { const d = e.dur || 1, F = bp(1, 1.6), G = bp(1, 2.2); return [d, t => { const u = t / d, k = ss(0, .22, u) * ss(1, .35, u), x = ns(); return (F(x, 620 * (e.pitch || 1))[1] + G(x, 1750 * (e.pitch || 1))[1] * .55) * k * .8; }]; },
  hum(e) { const d = e.dur || .6, f = 128 * (e.pitch || 1); let ph = 0; return [d, t => { const u = t / d; ph += f * (1 + .09 * Math.sin(Math.PI * u) + .006 * Math.sin(TAU * 5.2 * t)) / SR; let s = 0; for (let h = 1; h < 9; h++) s += Math.sin(TAU * ph * h) / h * Math.exp(-Math.pow((f * h - 260) / 330, 2)); return s * ss(0, .12, u) * ss(1, .7, u) * .7; }]; },
  note(e) { const f = 220 * (e.pitch || 1), d = e.dur || 3; return [d, t => { const k = ss(0, .30, t / d) * ss(1, .45, t / d); return k * .3 * (Math.sin(TAU * f * t) + .6 * Math.sin(TAU * f * 1.003 * t) + .3 * Math.sin(TAU * f * 2 * t) + .25 * Math.sin(TAU * f * 1.5 * t)); }]; },
  splash(e) { const F = bp(1, .9), dr = Array.from({ length: 22 }, () => [rnd() * .5, 500 + 1500 * rnd(), rnd()]); return [1.2, t => { let s = F(ns(), 900 + 3500 * Math.exp(-t * 6))[1] * Math.exp(-t * 6) * ss(0, .01, t); for (const [a, f, k] of dr) if (t > a) s += .22 * k * Math.sin(TAU * (f * (t - a) + 1600 * (t - a) ** 2)) * Math.exp(-(t - a) * 42); return s; }]; },
  // beds: they fill dur and fade in and out by themselves
  wind(e) { const d = e.dur || dur, F = bp(1, 1.2), G = bp(1, 3), w = n1(); return [d, t => { const g = .55 + .45 * w(t * .5), x = ns(); return (F(x, (260 + 180 * w(t * .35 + 9)) * (e.pitch || 1))[0] * 1.3 + G(x, (640 + 260 * w(t * .4 + 30)) * (e.pitch || 1))[1] * .35 * g) * g * ss(0, .6, t) * ss(d, d - .6, t); }]; },
  room(e) { const d = e.dur || dur, F = bp(1, .7); return [d, t => F(ns(), 170 * (e.pitch || 1))[0] * 1.3 * ss(0, .4, t) * ss(d, d - .4, t)]; },
  fire(e) { const d = e.dur || dur, F = bp(1, .8), G = bp(1, 2), w = n1(); let c = 0; return [d, t => { if (rnd() < 9 / SR) c = .5 + rnd(); c *= .9965; const x = ns(); return (F(x, 260)[0] * (.7 + .3 * w(t * 9)) + G(x * c, 2600)[1] * 1.6) * ss(0, .3, t) * ss(d, d - .3, t); }]; },
  sea(e) { const d = e.dur || dur, F = bp(1, .7), w = n1(); return [d, t => { const k = .35 + .65 * Math.pow(.5 + .5 * Math.sin(TAU * t / 6.5 - 1.2), 2); return F(ns(), 300 + 1900 * k)[0] * k * ss(0, .6, t) * ss(d, d - .6, t); }]; },
  night(e) { const d = e.dur || dur; return [d, t => { let s = 0; for (const [f, r, o] of [[4100, 1.7, 0], [4650, 2.1, .4]]) { const u = ((t + o) * r) % 1; if (u < .45) s += Math.sin(TAU * f * t) * Math.pow(Math.max(0, Math.sin(TAU * 15 * u)), 2); } return s * .12 * ss(0, .5, t) * ss(d, d - .5, t); }]; },
  bird(e) { const p = e.pitch || 1; let ph = 0; return [.9, t => { const u = (t * 4.2) % 1, k = Math.floor(t * 4.2); if (k > 2) return 0; ph += (2900 + 1100 * Math.sin(Math.PI * u) * (k === 1 ? -.6 : 1)) * p / SR; return Math.sin(TAU * ph) * Math.pow(Math.sin(Math.PI * Math.min(1, u * 1.6)), 2) * .5 * (u < .62 ? 1 : 0); }]; },
  owl(e) { const p = e.pitch || 1; let ph = 0; return [1.9, t => { const k = t < .32 ? Math.sin(Math.PI * t / .32) : t > .55 && t < 1.7 ? Math.sin(Math.PI * Math.pow((t - .55) / 1.15, .7)) : 0; ph += 385 * p * (1 - .05 * Math.max(0, t - .6)) / SR; return (Math.sin(TAU * ph) + .12 * Math.sin(TAU * 2 * ph)) * k * .7; }]; }
};
const BED = ['wind', 'room', 'fire', 'sea', 'night']; let bad = 0;
ev.forEach((e, i) => {
  if (!T[e.type]) { console.error(`sound.json: unknown type "${e.type}". Types: ${Object.keys(T).join(', ')}`); bad = 1; return; } seed = 77 + i * 7919; const [d, f] = T[e.type](e), n = Math.ceil(d * SR), buf = new Float64Array(n); let pk = 1e-9, en = 0; for (let j = 0; j < n; j++) { buf[j] = f(j / SR); pk = Math.max(pk, Math.abs(buf[j])); en += buf[j] * buf[j]; }
  const g = Math.pow(10, (e.gain === undefined ? -12 : e.gain) / 20) / (BED.includes(e.type) ? Math.sqrt(en / n) * 1.0 : pk), pan = cl(e.pan || 0, -1, 1), gl = Math.cos((pan + 1) * Math.PI / 4) * 1.2, gr = Math.sin((pan + 1) * Math.PI / 4) * 1.2, o = Math.round((e.t || 0) * SR), far = e.far === undefined ? .15 : e.far, lp = bp(1, .7), cut = 18000 * Math.pow(.12, e.far || 0);
  for (let j = 0; j < n; j++) { const k = o + j; if (k < 0 || k >= N) continue; const fade = Math.min(1, (n - j) / 240), s = (e.far ? lp(buf[j], cut)[0] : buf[j]) * g * fade; L[k] += s * gl * (1 - .5 * far); R[k] += s * gr * (1 - .5 * far); VL[k] += s * gl * far; VR[k] += s * gr * far; }
});
if (bad) process.exit(1);
// a small hall for everything with "far", so sounds share one space
const comb = (x, ms, g) => { const D = Math.round(ms * SR / 1000), y = new Float64Array(N); let lp = 0; for (let i = 0; i < N; i++) { const d = i >= D ? y[i - D] : 0; lp += .35 * (d - lp); y[i] = x[i] + g * lp; } return y; }, apass = (x, ms, g) => { const D = Math.round(ms * SR / 1000), y = new Float64Array(N); for (let i = 0; i < N; i++) y[i] = -g * x[i] + (i >= D ? x[i - D] + g * y[i - D] : 0); return y; };
const hall = (x, o) => { const s = new Float64Array(N); for (const m of [43.7, 51.1, 58.3, 67.9]) { const c = comb(x, m + o, .80); for (let i = 0; i < N; i++) s[i] += c[i] * .22; } return apass(apass(s, 5.3 + o * .3, .6), 12.7 + o * .3, .55); }, hl = hall(VL, 0), hr = hall(VR, 1.9);
let pk = 0; for (let i = 0; i < N; i++) { const f = Math.min(1, i / 480, (N - i) / 4800); L[i] = Math.tanh((L[i] + hl[i]) * f); R[i] = Math.tanh((R[i] + hr[i]) * f); pk = Math.max(pk, Math.abs(L[i]), Math.abs(R[i])); }
const k = pk > 1e-6 ? Math.min(4, .71 / pk) : 1, b = Buffer.alloc(44 + N * 4); b.write('RIFF', 0); b.writeUInt32LE(36 + N * 4, 4); b.write('WAVEfmt ', 8); b.writeUInt32LE(16, 16); b.writeUInt16LE(1, 20); b.writeUInt16LE(2, 22); b.writeUInt32LE(SR, 24); b.writeUInt32LE(SR * 4, 28); b.writeUInt16LE(4, 32); b.writeUInt16LE(16, 34); b.write('data', 36); b.writeUInt32LE(N * 4, 40);
for (let i = 0; i < N; i++) { b.writeInt16LE(Math.round(L[i] * k * 32767), 44 + i * 4); b.writeInt16LE(Math.round(R[i] * k * 32767), 46 + i * 4); }
fs.writeFileSync(process.argv[2] || path.join(DIR, 'sound.wav'), b); console.log(`Sound: ${ev.length} sounds, ${dur.toFixed(2)} s, peak ${(20 * Math.log10(pk * k)).toFixed(1)} dB`);

``````

</details>

