# Prompt 片段（收斂可用）

## Mode1 SOLID（region_edit · dens ref）
```
Exact-hole Mode-1 inpaint only inside the selected silhouette: densify the solid female martial artist to the crisp fabric/skin/glove detail of the reference. Keep {MOVE} stance, white short gi over black tank, black sash, grey cargo, black gloves/boots. Face 75AE SPIKY short upright golden hair, teal eyes, no long hair. Mid denoise ~0.5. Do not change pixels outside selection; lock background/shadows/wire outside hole. Never convert solid to wireframe.
```

## Mode1 WIRE（region_edit · dens ref）
```
Exact-hole Mode-1 inpaint only inside the selected silhouette: densify pure glowing cyan-blue translucent 3D polygon wireframe hologram to reference wire density. Keep {MOVE} pose, short spiky wire hair, zero solid skin/cloth, luminous cyan grid only. Do not change outside selection. Never convert wireframe into solid flesh.
```

## Mode1 FACE（T1 only）
```
Only inside selection (head/upper face): lock bone structure, teal irises, short upright spiky golden Super Saiyan hair to the reference face. No long hair. Do not change pose/outfit/outside pixels.
```

## FLF 段
```
Cinematic martial-arts FLF hop: start exactly on @{FIRST} and end exactly on @{LAST}. Forward-only continuous action, BE WATER fluid with short SNAP accents, no reverse. Keep one solid 75AE SPIKY fighter + one cyan wireframe twin only.
```

## FLF 跨組（ghost≡solid）
```
... Ghost of the cyan wireframe becomes the next solid: scene morphs forward-only from golden red-rock canyon dual into stormy ancient stone bridge dual while solid advances into step_in_jab and wire rises. Continuous forward only, BE WATER then snap, rain appears, no reverse.
```
