```
(defcfg
  linux-dev /dev/input/by-path/platform-i8042-serio-0-event-kbd
  "pointless cfg entry" "helloworld"
)

(defsrc
  grv  1    2    3    4    5    6    7    8    9    0    -    =    bspc
  tab  q    w    e    r    t    y    u    i    o    p    [    ]    \
  caps a    s    d    f    g    h    j    k    l    ;    '    ret
  lsft z    x    c    v    b    n    m    ,    .    /    rsft
  lctl lmet lalt           spc            ralt rmet rctl   kp8 kp9 kprt
)

(defalias
  ;; toggle layer aliases
  num (layer-toggle numbers)
  chr (layer-toggle chords)
  arr (layer-toggle arrows)
  msc (layer-toggle misc)
  lay (layer-toggle layers)
  mse (layer-toggle mouse)

  ;; change the base layer between qwerty and dvorak
  dvk (layer-switch dvorak)
  qwr (layer-switch qwerty)
  hyp (layer-switch hyper)

  ;; tap-hold keys with letters for tap and layer change for hold
  anm (tap-hold-release 200 200 a @num)
  oar (tap-hold-release 200 200 o @arr)
  ech (tap-hold-release 200 200 e @chr)
  umc (tap-hold-release 200 200 u @msc)
  grl (tap-hold-release 200 200 grv @lay)
  .ms (tap-hold-release 200 200 . @mse)

  ;; tap for capslk, hold for lctl
  cap (tap-hold-release 200 200 caps lctl)

  ;; chords
  csv C-S-v
  csc C-S-c
)

(defalias
  ;; shifted keys
  { S-[
  } S-]
  : S-;
  ral (tap-hold-release 200 200 sldr ralt)
)

(defalias
  alp (multi a b c d e f g h i j k l m n o p q r s t u v w x y z)
  ls (macro l s spc - a l ret)
)

(deflayer dvorak
  @grl 1    2    3    4    5    6    7    8    9    0    [    ]    bspc
  tab  '    ,    @.ms p    y    f    g    c    r    l    /    =    \
  @cap @anm @oar @ech @umc i    d    h    t    n    s    -    ret
  lsft ;    q    j    k    x    b    m    w    v    z    @vim
  lctl lmet lalt           spc            @ral sldr rctl ret C-r (tap-hold 200 200 kprt rctl)
)

(deflayer qwerty
  @grl 1    2    3    4    5    6    7    8    9    0    -    =    bspc
  tab  q    w    e    r    t    y    u    i    o    p    [    ]    \
  caps a    s    d    f    g    h    j    k    l    ;    '    ret
  lsft z    x    c    v    b    n    m    ,    .    /    rsft
  lctl lmet lalt           spc            ralt rmet rctl _ _ _
)

(deflayer hyper
  @grl C-S-M-A-1    C-S-M-A-2    C-S-M-A-3    C-S-M-A-4    C-S-M-A-5    C-S-M-A-6    C-S-M-A-7    C-S-M-A-8    C-S-M-A-9    C-S-M-A-0    -    =    bspc
  tab  C-S-M-A-q    C-S-M-A-w    C-S-M-A-e    C-S-M-A-r    C-S-M-A-t    C-S-M-A-y    C-S-M-A-u    C-S-M-A-i    C-S-M-A-o    C-S-M-A-p    [    ]    \
  caps C-S-M-A-a    C-S-M-A-s    C-S-M-A-d    C-S-M-A-f    C-S-M-A-g    C-S-M-A-h    C-S-M-A-j    C-S-M-A-k    C-S-M-A-l    ;    '    ret
  lsft C-S-M-A-z    C-S-M-A-x    C-S-M-A-c    C-S-M-A-v    C-S-M-A-b    C-S-M-A-n    C-S-M-A-m    ,    .    /    rsft
  lctl lmet lalt           spc            ralt rmet rctl _ _ _
)

(deflayer layers
  _    @qwr @dvk lrld @hyp _    _    _    _    _    _    _    _    _
  _    _    _    _    _    _    _    _    _    _    _    _    _    _
  _    _    _    _    _    _    _    _    _    _    _    _    _
  _    _    _    _    _    _    _    _    _    _    _    _
  _    _    _              _              _    _    _ _ _ _
)

(deflayer numbers
  _    _    _    _    _    _    nlk  kp7  kp8  kp9  _    _    _    _
  _    _    C-S-tab C-tab _ XX  _    kp4  kp5  kp6  -    _    _    _
  _    _    C-z  C-y  M-tab XX  _    kp1  kp2  kp3  +    _    _
  _    C-z  C-x  C-c  C-v  XX   _    kp0  kp0  .    /    _
  _    _    _              _              _    _    _ _ _ _
)

(deflayer misc
  _    _    _    _    _    _    _    _    _    _    _    _    _    _
  _    _    _    _    _    _    ins  @{   @}    [   ]    _    _    _
  _    _    _    _    C-u  _    C-bspc bspc esc ret @ral _    _
  _    C-z  C-x  C-c  C-v  _    _    del  _    _    _    _
  _    _    _              _              _    _    _ _ _ _
)

(deflayer chords
  _    _    _    _    _    _    _    _    _    _    _    _    _    _
  _    _    _    _    _    _    _    _    @csc _    @ls  _    _    _
  _    @alp _    _    C-u  _    C-d  _    S-;  _    C-s  _    _
  _    _    _    _    _    _    C-b  _    _    @csv _    _
  _    _    _              _              _    _    _ _ _ _
)

(deflayer arrows
  _    f1   f2   f3   f4   f5   f6   f7   f8   f9   f10  f11  f12  _
  _    _    _    _    _    _    C-S-tab pgup up pgdn C-tab _  _    _
  _    _    _    _    _    _    home left down rght end  _    _
  _    _    _    _    _    _    _    _    C-w  _    _    _
  _    _    _              _              _    _    _ _ _ _
)

(deffakekeys
  shift lsft
)

(defalias
  sup (release-key lsft)
  sdn (on-press-fakekey shift press)
  vim-norm (layer-switch vim-normal)
  vim-vis  (layer-switch vim-visual)
  vim @vim-norm
  vmn (multi @sup @vim-norm)
  vmv (multi @sdn @vim-vis)
  vmw C-rght
  vmb C-left
  vmx (multi C-x @sup (layer-switch vim-normal))
  vdk (multi @sup @dvk)
  vvy (multi @vmn C-c)
  vvx (multi @vmn C-x)
  vvp (multi @vmn C-v)
  vvd (multi @vmn bspc)
)

(deflayer vim-normal
  XX   XX   XX   XX   end  XX   XX   XX   XX   XX   home XX   XX   XX 
  XX   XX   XX   XX   C-v  XX   XX   XX   up   C-y  XX   XX   XX   XX 
  XX   XX   XX   XX   C-z  @vdk home left down rght end  XX   XX 
  XX   XX   XX   XX   M-v  del  @vmb XX   @vmw @vmv XX   XX 
  XX   XX   XX             XX             XX   XX   XX XX XX XX 
)

(deflayer vim-visual
  XX   XX   XX   XX   end  XX   XX   XX   XX   XX   home XX   XX   XX 
  XX   XX   XX   XX   @vvp @vvy XX   XX   up   XX   XX   XX   XX   XX 
  XX   XX   XX   XX   XX   @vdk @vvd left down rght end  XX   XX 
  XX   XX   XX   XX   M-v  @vvx @vmb XX   @vmw @vmn XX   XX 
  XX   XX   XX             XX             XX   XX   XX XX XX XX 
)

(defalias
  mwu (mwheel-up 50 120)
  mwd (mwheel-down 50 120)
  mwl (mwheel-left 50 120)
  mwr (mwheel-right 50 120)
)

(deflayer mouse
  _    _    _    _    _    _    _    _    _    _    _    _    _    _
  _    @mwu bck  _    fwd  _    _    _    _    _    _    _    _    _
  _    @mwd mlft _    mrgt mmid _    _    _    _    _    _    _
  _    _    _    _    _    _    _    _    _    _    _    _
  _    _    _              _              _    _    _ _ _ _
)

(defseq "git status" (g s t))
(defseq "git commit --amend --no-edit" (g c a))
(defseq "git rebase -i HEAD~" (g r e b))
(defseq "git log --pretty=oneline --abbrev-commit" (g l s))
(defseq "git diff --ignore-space-change" (g d f))
(defseq "git diff --ignore-space-change --cached" (g d c))
(defseq "git push -f" (g p f))
(defseq "git commit -m 'fix_this_commit_message'" (g c m))

(deffakekeys
  "git status" (macro g i t spc s t a t u s)
  "git commit --amend --no-edit" (macro g i t spc c o m m i t spc - - a m e n d spc - - n o - e d i t)
  "git rebase -i HEAD~" (macro g i t spc r e b a s e spc - i spc S-h S-e S-a S-d S-grv)
  "git log --pretty=oneline --abbrev-commit" (macro
    g i t spc l o g spc
      - - p r e t t y = o n e l i n e spc
      - - a b b r e v - c o m m i t
  )
  "git diff --ignore-space-change" (macro
    g i t spc d i f f spc
      - - i g n o r e - s p a c e - c h a n g e
  )
  "git diff --ignore-space-change --cached" (macro
    g i t spc d i f f spc
      - - i g n o r e - s p a c e - c h a n g e spc
      - - c a c h e d
  )
  "git push -f" (macro g i t spc p u s h spc - f)
  "git commit -m 'fix_this_commit_message'" (macro
    g i t spc c o m m i t spc
      - m spc ' f i x S-- t h i s S-- c o m m i t S-- m e s s a g e '
  )
)
```