# Effects

268 effects across 12 categories. 261 ship as modules in this release; 7 time effects (marked †) need the host `ec.source_at` import and are not included yet.

| Category | Effects |
| --- | ---: |
| Adjust | 8 |
| Blur & Sharpen | 19 |
| Color Correction | 15 |
| Composite | 1 |
| Distort | 38 |
| Generate | 27 |
| Keying | 4 |
| Light | 25 |
| Render | 3 |
| Stylize | 53 |
| Time | 10 |
| Transition | 65 |
| **Total** | **268** |

## Adjust

| Effect | Description |
| --- | --- |
| `S_ChannelSwitcher` | Reorders RGBA channels with per-output scaling and offset, optional premultiply and source mixing. |
| `S_ClampChroma` | Clamps chroma magnitude and luma to limits, then rescales each for broadcast-safe or stylised colour. |
| `S_Flicker` | Random and wave exposure flicker with independent RGB amplitude and seed. |
| `S_Gamma` | Per-channel gamma from source to destination exponents with scale-lights and offset-darks. |
| `S_HueSatBright` | Combined hue rotation, saturation and brightness in one HSL pass. |
| `S_Threshold` | Per-channel hard or soft threshold with additive colour offset and saturation. |
| `S_Tint` | Tints dark and light regions toward separate colours, with light scaling, dark offset and source saturation. |
| `S_TriTone` | Three-colour interpolation driven by source brightness, with per-segment stop positions and softness. |

## Blur & Sharpen

| Effect | Description |
| --- | --- |
| `S_Blur` | A clean, wide gaussian blur with a mix control for diffusion and softening. |
| `S_BlurChannels` | Per-channel box/triangle/Gauss blur with relative X/Y sizes, scaling and offsets. |
| `S_BlurChroma` | Separates luma and chroma, blurs each independently with relative X/Y sizes, then rescales and recombines. |
| `S_BlurMoCurves` | Curve-driven transform blur: zoom, rotate, shift, wrap modes and optional motion blur. |
| `S_Chromatic Blur` | Radial red/blue separation that emulates lens chromatic aberration. |
| `S_Convolve` | Analytic-kernel convolution with selectable kernel shapes, autoscaling, gamma, threshold, chromatic aberration and combine modes. |
| `S_Deband` | Edge-aware diffusion that smooths colour banding in flat areas while protecting edges, with optional pre/post blur. |
| `S_Defocus` | Lens defocus with polygonal bokeh and boosted highlights. |
| `S_DefocusPrism` | Ring defocus that separates the colour channels into rings of different radii and widths, with a polygonal iris, bokeh weighting, gauss smoothing and edge modes. |
| `S_EdgeAwareBlur` | Range-weighted blur that smooths regions of similar colour while preserving edges, with relative X/Y size, edge smoothing and three edge-preservation strengths. |
| `S_EdgeBlur` | Detects edges in the source and blurs only there, with edge width, strength, threshold and an edges-only view. |
| `S_FreeLens` | Detached-lens simulation: tilt/shift focal plane, defocus, chromatic aberration, distortion and light leak. |
| `S_Glint` | Point-detected specular glints: connected-component highlight detection, 2-12 ray stars, soft core and tint. |
| `S_Glow` | Multi-scale threshold bloom with fitted falloff, aspect/angle, chromatic dispersion, tint, lens dirt and tone mapping. |
| `S_GrainRemove` | Edge-aware grain removal with independent luma and chroma smoothing and an edges view. |
| `S_Motion Blur` | Directional shutter blur with a selectable sample count. |
| `S_Radial Blur` | Zoom blur toward a point, for punch-ins and speed ramps. |
| `S_Sharpen` | Unsharp-mask detail enhancement with a noise threshold. |
| `S_SoftFocus` | Soft-focus diffusion with blurred/source mix, brightness lift and dark offset. |

## Color Correction

| Effect | Description |
| --- | --- |
| `S_Black & White` | Channel-mixed monochrome with contrast and tinting. |
| `S_Color Grade` | Exposure, contrast, saturation, temperature and tint in one pass. |
| `S_ColorFuse` | Fuses three stacked colour looks with per-slot strength, like a three-slot LUT chain. |
| `S_Duotone` | Maps luminance between two colours for graphic duotone looks. |
| `S_Film Look` | Film emulation with warmth, contrast, halation, grain and vignette. |
| `S_Hotspots` | Extracts and boosts the bright areas above a per-channel threshold, with input blur and saturation. |
| `S_Hue Saturation` | Hue rotation with saturation and lightness, using a fast colour matrix. |
| `S_Invert` | Inverts luma, chroma, individual RGB channels or alpha, with light/dark tints, scale, offset and saturation. |
| `S_Levels` | Input black/white, gamma, lift and gain with a smooth lookup table. |
| `S_MultiTone` | Eight-stop gradient map: each colour stop sits at a brightness position, with per-stop enables, segment softness and a mix back to the source. |
| `S_QuadTone` | Four-stop gradient map with independent stop positions and per-segment softness, mixed back over the source. |
| `S_ShowBadColors` | Diagnostic overlay that flags pixels outside the RGB, luma and chroma bounds, with separate high/low colours, matte inversion and matte-only output. |
| `S_Solarize` | Solarisation and channel inversion above a soft threshold. |
| `S_VintageColor2Strip` | Two-strip Technicolor emulation: red and blue-green filter records dyed and screened together. |
| `S_VintageColor3Strip` | Three-strip Technicolor emulation built from complementary colour masks and a key layer. |

## Composite

| Effect | Description |
| --- | --- |
| `S_MatteOps` | Matte processing: grow or shrink edges, soften with box/triangle/gauss, add animated fractal edge noise and choose how the matte is written back. |

## Distort

| Effect | Description |
| --- | --- |
| `S_Block Glitch` | Animated block displacement with channel splitting for digital glitches. |
| `S_Bulge` | Lens bulge and pinch distortion inside a circular radius. |
| `S_Chromatic` | Directional or radial RGB channel separation. |
| `S_Displacement` | Refract pixels with a procedural, luminance or radial displacement map. |
| `S_Distort` | Glass-lens warp driven by the gradient of the blurred source luma, with per-axis amounts, direction rotation and wrap modes. |
| `S_DistortBlur` | Directional blur along the gradient of the blurred source luma, giving a streaky glass-lens smear. |
| `S_DistortChroma` | Warps the red and blue channels by different amounts along the lens gradient, splitting chroma like a textured prism. |
| `S_DistortRGB` | Warps red, green and blue by independent amounts along the gradient of the blurred source luma, with rotation and wrap modes. |
| `S_Feedback` | Iterated warp feedback: rotation, zoom and shift recombine the accumulated image with the source, building spiral tunnels with selectable combine modes. |
| `S_FeedbackBubble` | Feedback loop warped each step by a bubble magnification: radius, strength, centre, fade and combine mode shape the repeating orb. |
| `S_FeedbackDistort` | Feedback loop whose warp each step follows the gradient of the accumulated image, with lens smoothing, direction rotation and combine modes. |
| `S_InfiniteZoom` | Self-similar infinite zoom through logarithmically repeated source levels, with twist, spiral strands, rotation, shift and wrap modes. |
| `S_KaleidoPolar` | Polar kaleidoscope with mirrored angular repeats, centre, rotation, stretch, inside shift and blend amount. |
| `S_KaleidoRadial` | Radial kaleidoscope with mirrored sections, inside rotation and shift, wrap modes and blend amount. |
| `S_Kaleidoscope` | Mirrored radial symmetry for kaleidoscopic patterns. |
| `S_Perspective` | Projective keystone and zoom warp for tilts, squeezes and wide-angle looks. |
| `S_Polar` | Polar and rectangular coordinate mapping: tiny planets, tunnels and unwraps. |
| `S_Ripple` | Concentric water ripples radiating from a point. |
| `S_Shake` | Repeatable handheld camera shake with translation, zoom, rotation and optional motion blur. |
| `S_StretchFrameEdges` | Stretches the frame edges outward: the centre keeps its width while the borders are squeezed, with a linear/parabolic blend, border crop and wrap modes. |
| `S_StripSlide` | Slides angled strips of the source sideways, with per-strip ordering, size randomisation, motion blur and a slow-start curve. |
| `S_Tiles` | Mirrored, repeated or offset tile grids of the frame. |
| `S_Turbulence` | Multi-octave turbulent flow field applied as a warp. |
| `S_Twirl` | Rotate pixels around a centre with a smooth radial falloff. |
| `S_WarpBubble` | Spherical bubble lens: radial magnification with aspect, radius and adjustable falloff softness. |
| `S_WarpBubble2` | Two independent noise fields drive a liquid warp, each with its own amplitude, frequency, octaves, seed, shift and drift. |
| `S_WarpChroma` | Chromatic aberration that increases with distance from a centre point, radial or tangential. |
| `S_WarpCornerPin` | Four-corner projective warp: each frame corner can be pulled anywhere and the rest follows a homography. |
| `S_WarpDrops` | Water-drop lenses: randomised drifting droplets refract the image, positive or negative. |
| `S_WarpFishEye` | Radial fisheye or pincushion projection with zoom around a movable centre. |
| `S_WarpMagnify` | Elliptical magnifier with a flat centre and soft edge, positive to zoom in or negative to minify. |
| `S_WarpPerspective` | Puts the source on a rotatable 3D plane: latitude, swing and roll aim it, shift slides it, z_dist and tele lens width set distance and perspective, and wrap controls the area beyond the plane. |
| `S_WarpPuddle` | Noise-masked puddle refraction with radial ripples from a movable centre. |
| `S_WarpPuff` | Radial puff or pinch with animated angular wobble around a movable centre. |
| `S_WarpRepeat` | Repeats a warp over several steps, interpolating shift, rotation and zoom from a start state to an end state. |
| `S_WarpTransform` | Affine transform: independent scale, rotation, shear and translation about a movable centre with wrap modes. |
| `S_WarpWaves2` | Two independent directional sine waves with per-wave amplitude, angle, displacement, frequency and phase. |
| `S_Wave` | Sinusoidal displacement with adjustable wavelength and direction. |

## Generate

| Effect | Description |
| --- | --- |
| `S_Caustics` | Animated ridged light caustics for water, glass and pools. |
| `S_Clouds` | Layered fBm clouds ramped between two colours, with shifting, boiling animation and six background combine modes. |
| `S_Dust` | Drifting dust specks in a pseudo-3D box: soft discs whose size and brightness follow depth, with colour, drift speed and direction. |
| `S_Fractal Noise` | Domain-warped fractal clouds with two-colour mapping and blend modes. |
| `S_Gradient` | Linear, radial, angular and diamond gradients with blend modes. |
| `S_GradientMulti` | Smooth multi-colour gradient from up to six weighted control points, with per-point size and softness, falloff and background combine modes. |
| `S_Grid` | Perspective 3D grid with floor and ceiling planes, major lines, roll/swing/latitude camera angles and source combine modes. |
| `S_Lightning` | Procedural lightning bolts with branching glow and colour. |
| `S_MuzzleFlash` | Procedural gun muzzle flash: noisy primary plume and secondary spike fan, gun/variant shapes, mid-density tone curve, glow and screen/add/only combine. |
| `S_Particles` | Animated snow, rain, embers or dust motes with wind and depth variation. |
| `S_Plasma` | Classic animated plasma field mapped between two colours. |
| `S_Shape` | Procedural polygon or star with pointiness, roundness, swirl, rotation and anisotropic scale, filled by a two-colour ramp and combined with the background. |
| `S_Starfield` | Procedural star fields with twinkle and optional radial warp streaks. |
| `S_TextureCells` | Jittered cellular centres with rotating orientation, colour ramp and dark cell borders. |
| `S_TextureChromaSpiral` | Source warped into a noisy spiral with per-channel angular offsets, radius wrapping and z controls. |
| `S_TextureFolded` | Repeatedly folded sampling domain evaluated as fractal noise, with independent fold frequency, octaves and speed. |
| `S_TextureLoops` | Noise-warped concentric rings: three harmonic layers combined by add, screen, diff or comparison with thickness and softness. |
| `S_TextureMicro` | Fine high-octave noise thresholded into a speckled field with boil animation, detail softness and a start shift. |
| `S_TextureMoire` | Two rotated radial gratings multiplied into an interference field with per-channel ring phases and saturation. |
| `S_TextureNeurons` | Noise-perturbed radial filaments with distance glow, per-channel falloff, thickness, twist and morph animation. |
| `S_TextureNoiseEmboss` | A noise height field lit like a bumpy surface, with light direction, highlight size/brightness and gradient scaling. |
| `S_TextureNoisePaint` | Noise-directed painterly strokes with sharpening, stroke frequency/length and saturation. |
| `S_TexturePlasma` | Layered noise plasma with a thresholded core, per-channel glow falloff, phase animation and tint colours. |
| `S_TextureRidges` | Multi-octave ridged fractal with octave frequency/gain and an inversion threshold, colour-ramped and scaled. |
| `S_TextureSpots` | Jittered cellular spots with a warpable, animatable domain, adjustable radius, colour ramp and inversion. |
| `S_TextureTiles` | Repeating tile pattern: morphing hexagon/triangle/diamond/star cells with size, squash, softness and blend modes. |
| `S_TextureWeave` | Woven-strand texture: independent horizontal and vertical strand frequency, octaves and drift, with sharpening and colour ramp. |

## Keying

| Effect | Description |
| --- | --- |
| `S_Chroma Key` | RGB chroma keyer with soft matte and coloured spill suppression. |
| `S_Despill` | Removes green or blue contamination from keyed edges and skin tones. |
| `S_Luma Key` | Luminance keyer for removing black or white backgrounds. |
| `S_Matte Choke` | Erodes, grows or feathers the alpha channel of a matte. |

## Light

| Effect | Description |
| --- | --- |
| `S_Aurora` | Flowing procedural aurora curtains in two colours. |
| `S_BokehLights` | Drifting out-of-focus light discs with polygonal shapes, bokeh ring, hue/brightness variation and source-colour pickup. |
| `S_DropShadow` | Soft alpha/luma drop shadow with offset, blur, foreground opacity and expand-borders. |
| `S_Edge Glow` | Sobel edge detection with a coloured glow and crisp core line. |
| `S_EdgeRays` | Radial rays generated from image edges rather than a bright-pass source. |
| `S_Flashbulbs` | Scattered camera flashbulbs with elliptical glare, per-bulb brightness variation and decay. |
| `S_Glare` | Star glare thrown from bright areas with ray count, length, colour and hue controls. |
| `S_GlowAura` | Gradient-following aura lines with per-channel frequency and phase, twist and blend modes. |
| `S_GlowDarks` | Blurs the dark areas and folds them back for a smoky look with animated atmosphere. |
| `S_GlowDist` | Distance-graded glow: clean near the centre point, blooming toward the far field. |
| `S_GlowNoise` | Threshold glow attenuated by animated fractal noise with jittered regeneration. |
| `S_GlowOrthicon` | Dark glow: bright areas darken their surroundings for an orthicon tube look. |
| `S_GlowRainbow` | Edge glow tinted by a distance-varying rainbow with hue and saturation controls. |
| `S_GlowRings` | Source-driven ring glow: per-channel halo bands around bright areas, with threshold, combine and background controls. |
| `S_Halation` | Red-weighted halation bloom around highlights with edge dimming, inside suppression, tint and screen/add combines. |
| `S_LaserBeam` | Science-fiction laser beam between two points that grows along its path, with perspective, core/edge colours, shapes, breakup, atmosphere and combine modes. |
| `S_Lens Flare` | Element-based lens flare: core, halo, ghosts, anamorphic streak, starburst, chromatic shift, auto hotspot. |
| `S_Light Rays` | Smooth volumetric god rays with a controllable source, length, decay, threshold and quality. |
| `S_Light Sweep` | Animated band of light that travels across the frame over time. |
| `S_Light Wrap` | Directional edge light that wraps around contrast and alpha boundaries. |
| `S_LightLeak` | Three rotating elliptical light-leak elements with three-stop colour ramps, noise, flicker, glow and combine modes. |
| `S_Sparkles` | Twinkling four-point star sparkles that latch onto highlight detail. |
| `S_SparklesColor` | Star sparkles with a per-star hue spread, star-point count and optional highlight tint. |
| `S_SpotLight` | 2D spotlight with position, aim, spread, softness, falloff and colour. |
| `S_Streaks` | Zoom/rotate streaks: bright parts are integrated along a path between two zoom-rotate-shift mappings, then added or screened over the darks. |

## Render

| Effect | Description |
| --- | --- |
| `S_Grunge` | Multi-stamp procedural grunge: three style collections, frame vignette, coherent blink, shake, blur and emboss. |
| `S_Luna` | Procedural moon: bump-lit sphere with lunar phase, earth glow, rainbow halo, atmospheric glow and background combine modes. |
| `S_TextureFlux` | Animated fBm domain-warp texture with bubble, morph, colour ramp and source displacement. |

## Stylize

| Effect | Description |
| --- | --- |
| `S_AutoPaint` | Painterly brush-stroke rendering of the source with three styles, stroke controls and optional source mixing. |
| `S_BandPass` | X-ray-like band-pass filter: the difference of two anisotropic blurs, scaled, offset and saturated. |
| `S_Beauty` | Portrait beauty: skin-tone masked edge-aware smoothing, glow, hue/saturation and soft focus. |
| `S_BleachBypass` | Silver-retention bleach bypass: overlaid luma, reduced saturation, tone scaling and optional film grain. |
| `S_Cartoon` | Cel-shaded colours with smoothed ink outlines. |
| `S_Crosshatch` | Pen-sketch crosshatching: four rotated stroke layers gated by luma bands, with dashed hand-drawn strokes in pencil or chalk mode. |
| `S_Diffuse` | Scrambles pixels with a two-field noise displacement scaled by amount and per-axis relative amounts, with clamp, tile or reflect wrapping. |
| `S_DigitalDamage` | Bad digital transmission: frozen blocks, horizontal shifts, chroma-split block noise, bright speckle and pixelation, all scaled by intensity. |
| `S_Dither` | Ordered Bayer or noise dithering for retro print and low-bit graphics. |
| `S_DogVision` | Canine-style blue/yellow colour vision with adjustable intensity and contrast. |
| `S_EdgeColorize` | Assigns hue by gradient direction to edges, with smoothing for thicker edges, saturation and an optional combine over the source. |
| `S_EdgeDetect` | Edge magnitude from luma or chroma gradients, with smoothing for thicker edges, scaling and inversion. |
| `S_EdgeDetectDouble` | Two chained edge detections with independent smoothing, producing double-stranded outlines. |
| `S_EdgesInDirection` | Directional edge detect: keeps edges whose orientation falls inside a range around a chosen direction, with smoothing and scaling. |
| `S_Emboss` | Directional relief lighting for embossed metal or carved looks. |
| `S_EmbossDistort` | Embosses and lens-warps the source using its own blurred luma as a relief map, lit from an adjustable direction. |
| `S_EmbossGlass` | Prismatic emboss: the relief map both warps and separates the colour channels, with directional lighting and a bumps-only view. |
| `S_EmbossShiny` | Relief emboss lit with a diffuse plus specular model: adjustable shininess and specular amount give polished or chrome highlights. |
| `S_Etching` | Etching/lithograph look: two crossing line screens whose thickness follows source luma, plus edge ink and gradient warping, over two ink colours. |
| `S_Film Grain` | Animated mono or colour grain with highlight- and shadow-weighted response. |
| `S_FilmBurn` | Film leader burn: soft shaped light leaks, grain, scratches, dust, stains, sprocket holes and vignette. |
| `S_FilmDamage` | Grain, stains, dust, hairs, scratches, gate shake, vignette, flicker and defocus for an aged-film look. |
| `S_FilmEffect` | Film-stock exposure and processing with negative/print stages, grain, glow and vignette. |
| `S_FlysEyeCircles` | Breaks the image into circle tiles, each showing a rotated, zoomed sample of the source. |
| `S_FlysEyeHex` | Breaks the image into hexagonal tiles, each showing a rotated, zoomed sample of the source. |
| `S_FlysEyeRect` | Breaks the image into rectangular tiles, each showing a rotated, zoomed sample of the source. |
| `S_GrainStatic` | Static mono and colour noise added over the source, with an RGB tint on the colour component. |
| `S_Halftone` | Rotated halftone dots, lines or cross-hatch screens. |
| `S_HalftoneColor` | Colour halftone screen with dot size, angle and contrast. |
| `S_HalfToneRings` | Duotone the source through a repeating tile of concentric rings, with ring count, phase, angle, width, sharpness and source smoothing. |
| `S_JpegDamage` | Block-based JPEG compression damage with luma/chroma separation and resolution control. |
| `S_Median` | Median filter for smoothing noise and creating a painted, smeared image. |
| `S_Neon` | Sobel edge lines turned into saturated neon tubes over a darkened plate. |
| `S_Oil Paint` | Kuwahara-style brush strokes with quantised paint colours. |
| `S_Old Film` | Sepia archive look with scratches, dust, gate flicker and vignette. |
| `S_Pixelate` | Mosaic pixels with optional rounded, soft-edged cells. |
| `S_PixelSort` | Pixel sorting along parallel, radial or circular lines: threshold runs are ordered by luma, channel, hue, saturation or brightness with random restarts. |
| `S_Posterize` | Quantises colours into flat, tintable poster bands. |
| `S_PseudoColor` | False-colour palette mapping driven by image luminance. |
| `S_PsykoBlobs` | Psychedelic blob generator: an fbm field drives per-channel cosine bands with independent frequencies and phases, optionally amplitude-scaled by the source. |
| `S_PsykoStripes` | Psychedelic stripe generator: a directional sine field drives per-channel cosine bands with independent frequencies and phases, optionally amplitude-scaled by the source. |
| `S_RomanTile` | Square or hex mosaic tiles sampled from the source, with per-tile jitter and height lighting, grout and opacity. |
| `S_Scanlines` | CRT scanlines with aperture mask, flicker and rolling bar. |
| `S_Sketch` | Pencil-sketch rendering by colour dodging a blurred inverse. |
| `S_Stained Glass` | Voronoi glass panes with dark leaded grout and saturated colour. |
| `S_TileScramble` | Breaks the image into rectangular tiles and shifts each one like a wall of small randomly oriented mirrors. |
| `S_TVDamage` | CRT/VHS reception damage: line wobble, ghosting, bars, colour stripes and static. |
| `S_UltraGrain` | Digital camera grain with per-channel amplitude and blur, darks/mids/brights weighting at per-channel midtone positions, grain size, mono grain, seed and temporal hold. |
| `S_VHSDamage` | Analog tape artifacts: chroma blur and shift, luma softness, tracking band tearing, scanlines and tape noise. |
| `S_Vignette` | Rounded-rectangle or ellipse vignette with softness, rotation, colour and seven combine modes. |
| `S_Watercolor` | Soft pigment bleeding over a textured paper base. |
| `S_Zebrafy` | Modulates the source with a blurred-luma-driven sinusoid for a black and white solarized look. |
| `S_ZebrafyColor` | Per-channel zebra modulation: independent red/green/blue frequencies and phases over blurred luma. |

## Time

| Effect | Description |
| --- | --- |
| `S_FieldRemove` | Adaptive deinterlacing: a motion matte from inter-line detail decides where the missing field is interpolated, leaving static areas sharp. |
| `S_FlickerRemove` | Removes temporal flicker by scaling the frame to a hold level measured over a rectangle. |
| `S_FlickerRemoveColor` | Removes temporal colour flicker by scaling each channel to a hold colour over a rectangle. |
| `S_FreezeFrame` † | Freezes motion into holds: each frame is repeated for Freeze Frames frames, with Frame Start offsetting the pattern. |
| `S_TimeAverage` † | Averages the current frame with the previous ones, all weighted equally, for motion echoes and long-exposure smears. |
| `S_TimeDisplace` † | Shifts each pixel through time by an amount taken from its own brightness, so different parts of the frame show different moments. |
| `S_TimeSlice` † | Cuts the frame into strips along a direction and gives each strip a different moment from the clip, turning motion into a fan or helix. |
| `S_TimeWarpRGB` † | Pulls the red, green and blue channels from different moments, for temporal colour fringing on motion. |
| `S_Trails` † | Feedback trails rebuilt from the previous frames: each step fades, tints and optionally blurs the history before it is combined with the new frame. |
| `S_TrailsDiffuse` † | Pixel-diffused feedback trails: every previous frame is softened by a diffusion pass before it joins the running history. |

## Transition

| Effect | Description |
| --- | --- |
| `S_CardFlip` | Card flip: the layer turns over around a horizontal or vertical axis with perspective, an adjustable shift and a soft shadow, revealing what is below. |
| `S_CutToDissolve` | Cut-to-dissolve: the source holds, dissolves across a window centred on the cut point, then is gone, with gamma and slow-in/out curve shaping. |
| `S_Dissolve` | Basic cross fade: the layer fades out uniformly to reveal what is below, with independent slow-in / slow-out curve shaping. |
| `S_DissolveAutoPaint` | Auto-paint dissolve: animated brush strokes paint the layer away, with brush size ramp, paint fade, per-frame jitter, seed and three stroke styles. |
| `S_DissolveBlur` | Fades the layer out while blurring it: the blur ramps in as the coverage drops, with anisotropic blur and a selectable filter. |
| `S_DissolveBubble` | Bubble dissolve: multi-octave noise refracts the layer along its gradient while the coverage bubbles away, with tiling and curve controls. |
| `S_DissolveDefocus` | Defocus dissolve: the layer blurs into bokeh (polygonal aperture, highlights, lens noise) while a shaped mask drains it away. |
| `S_DissolveDiffuse` | Diffuse dissolve: the layer smears and spreads outward with an anisotropic diffusion warp while its coverage fades, with tile or mirror edges. |
| `S_DissolveDigitalDamage` | Digital-damage dissolve: the layer breaks up with block noise, row shifts, pixelation, bright bands and inversion while it disappears. |
| `S_DissolveDistort` | Distort dissolve: a smooth two-field noise warp ripples the layer while it fades, with anisotropy, rotation, filtering and wrap modes. |
| `S_DissolveEdgeRays` | Edge-ray dissolve: edges or dark areas emit animated rays toward a drifting origin while the layer dissolves, with ray length, fade, shrink, shimmer and an edges preview. |
| `S_DissolveFilm` | Film dissolve: a density-curve fade with gamma shaping, for a filmic burn through to the layer below. |
| `S_DissolveFlashbulbs` | Flashbulb dissolve: randomly firing flashbulbs burst across the frame while the layer fades, with flash count, size, aspect, brightness variation, hold, decay and screen/add combine. |
| `S_DissolveGlare` | Glare dissolve: bright areas bloom into a rotating star glare while the layer dissolves, with spike count, thickness, aspect, hue, saturation, threshold and glare blur. |
| `S_DissolveGlint` | Glint dissolve: bright pixels streak along the axes and diagonals into a four-point glint that flashes while the layer dissolves, with per-axis brightness and size. |
| `S_DissolveGlintRainbow` | Rainbow glint dissolve: axis and diagonal streaks flash over the dissolve with per-channel colour shifts, fanning the glint into a prism fringe. |
| `S_DissolveGlow` | Fades the layer out through a bright glowing flash: the glow ramps up and down over the transition while the coverage drops. |
| `S_DissolveLensFlare` | Lens-flare dissolve: a procedural flare with core, anamorphic streak, halo ring, ghosts and star rays flashes over the layer as it dissolves, with pivot, hue, combine and background scaling. |
| `S_DissolveLightLeak` | Light-leak dissolve: an elliptical three-colour leak with glow, flicker, drift and a size ramp washes over the layer as it fades. |
| `S_DissolveLuma` | Luma-weighted fade: dark areas disappear first and bright areas last (invert for the reverse), with pattern softness and smoothing. |
| `S_DissolvePixelMosh` | Pixel-mosh dissolve: a smoothed block flow field smears the layer while a blocky noise mask, mixed with a pulse field, eats it away. |
| `S_DissolvePixelSort` | Pixel-sort dissolve: lines along Sort Angle are sorted inside threshold runs (ten sort keys, reverse, random restarts), smearing the layer away as the threshold sweeps. |
| `S_DissolvePuddle` | Puddle dissolve: a rippling elliptical puddle with soft rims and two noise harmonics drains the layer from its centre outward. |
| `S_DissolveRays` | Rays dissolve: bright areas smear into radial rays around a drifting origin while the layer dissolves, with ray length, reverse length, outer bias, shimmer, atmosphere, resolution and blur. |
| `S_DissolveShake` | Shake dissolve: the layer trembles with random and wave-driven offsets, per-channel split and motion blur while it fades away. |
| `S_DissolveSpeckle` | Speckle dissolve: a multi-octave noise field eats the layer away in fine grains, with edge softness and anisotropic density controls. |
| `S_DissolveStatic` | Plain static cross fade: the layer fades out uniformly to reveal what is below, with independent slow-in / slow-out curve shaping. |
| `S_DissolveTiles` | Tile dissolve: the layer breaks into a grid of tiles that dissolve in a random order, with tile aspect, rotation, stagger and a scramble warp. |
| `S_DissolveUltraGlow` | Ultra-glow dissolve: a thresholded wide glow with per-channel widths, an after-glow tail and streak passes washes over the layer as it fades out. |
| `S_DissolveVortex` | Vortex dissolve: the layer spirals away from a centre, with twist amount, rotation, inner radius and radial aspect controls. |
| `S_DissolveWaves` | Wave dissolve: a sine-displaced sweep rolls across the layer, with amplitude, frequency, direction, phase and a second harmonic. |
| `S_DissolveZap` | Electric dissolve: branching lightning bolts eat through the layer while a coloured glow pulses along them. |
| `S_FilmBurnTransition` | Film-burn transition: two flickering, noise-warped fire flashes eat the layer away, with a tinted burn front, combine modes and optional grain. |
| `S_FilmRoll` | Vertical film-roll reveal with gate borders, defocus, flicker, dust, scratches and glow. |
| `S_FlutterCut` | Flutter cut: a stuttering opacity pattern blends from the From-side frame counts to the To-side ones, with two colour flashes and pattern inversion. |
| `S_ParallaxStripsTransition` | Parallax strips transition: depth-sorted strips slide at different speeds while each one drains in a staggered order, with strip density, thickness, angle, variation and wrap controls. |
| `S_StripSlideTransition` | Strip slide transition: parallel strips leave one after another in a chosen order, each sliding sideways with optional motion blur, size randomisation, angle and shift. |
| `S_Swish3D` | Swish 3D: a perspective warp of the layer around a 3D-rotated plane with from/to amplitudes, shear, shift, anisotropic scale and a shaped fade. |
| `S_SwishPan` | Directional pan with crossing from/to positions, overlap and a motion smear that peaks mid-transition. |
| `S_TVChannelChange` | Analog-TV channel change: horizontal tearing, vertical roll, ghosting, snow, hue drift and a dead-air static window. |
| `S_WhipLash` | 2D whip transition: the layer lashes away with rotate, scale and shift while a directional RGB split smears the motion. |
| `S_WipeBlobs` | Organic blob wipe: a warped multi-octave noise field sweeps the layer away, with frequency, seed, aspect, warp and gradient controls. |
| `S_WipeBubble` | Bubble wipe: a ringed multi-octave noise field forms soap-like cells that pop away, with bubble lensing, edge width, frequency, per-axis wrap modes and seed controls. |
| `S_WipeCells` | Cell wipe: a jittered Voronoi grid dissolves from the cell centres outward or from the borders in, with cell density, seed, aspect and noise controls. |
| `S_WipeChecker` | Checker wipe: a zig-zag front moves through a rotated checkerboard, shrinking or growing each cell, with aspect and shift controls. |
| `S_WipeCircle` | Circle wipe: a growing or shrinking circle (oval, from any centre) removes the source inside or outside the shape. |
| `S_WipeClock` | Clock wipe: an edge (or two, when open and close angles differ) rotates around a centre, sweeping the source away. |
| `S_WipeClouds` | Cloud wipe: drifting multi-octave noise forms soft cloud banks that sweep the layer away, with density, aspect, seed, drift and gradient controls. |
| `S_WipeDiffuse` | Diffuse wipe: the wipe front smears the layer along a two-field noise warp while it drains, with tile or mirror wrapping of the field and samples. |
| `S_WipeDots` | Dot wipe: a rotated dot grid shrinks or grows away, with dot density, aspect, angle, shift and soft edge controls. |
| `S_WipeDoubleWedge` | Double wedge wipe: two opposite angular sectors grow or shrink around a centre, with a sharpenable profile and a noisy edge that drifts over time. |
| `S_WipeFlux` | Flux wipe: a morphing multi-octave noise field with gradient bias and bubble lensing sweeps the layer away, with scale, aspect, rotation, smoothing and seed controls. |
| `S_WipeFourWedges` | Four-wedge wipe that closes into an X, with noisy boundary, border band and per-channel glow. |
| `S_WipeLine` | Line wipe: a straight edge sweeps across the layer at any angle, removing the source behind it. |
| `S_WipeMoire` | Moire wipe: two radial ring patterns interfere and their beat pattern sweeps the layer away, with per-pattern centre, frequency, aspect and rotation, plus phase and gradient controls. |
| `S_WipePixelate` | Pixelate wipe: a rotated grid of blocks dissolves in a hashed order biased by a gradient, so the layer breaks up into chunky pixels. |
| `S_WipePlasma` | Plasma wipe: layered drifting sine fields warped by noise and pushed by a gradient sweep the layer away, with density, phase and noise controls. |
| `S_WipePointalize` | Pointillist wipe: a jittered field of short strokes drains the layer, with stroke angle, length, alignment, chunky cross-section and soft edges. |
| `S_WipeRectangle` | Rectangle wipe: a rotated rectangle grows or shrinks around a centre, with adjustable aspect. |
| `S_WipeRings` | Ring wipe: concentric rings with bulge, rotation, ellipse aspect, stripe shift and radial or directional gradient bias sweep the layer away. |
| `S_WipeStar` | Star wipe: a radial star polygon grows or shrinks around a centre, with point count, pointiness and aspect controls. |
| `S_WipeStripes` | Stripe wipe: angled bands with adjustable density, phase shift, noise warp and gradient bias sweep the layer away. |
| `S_WipeTiles` | Tile wipe: a rotated grid of hexagons, triangles, diamonds or stars shrinks or grows away, with shape morph, orientation, aspect and gradient controls. |
| `S_WipeWeave` | Weave wipe: over-under strands of a woven lattice drain away, with strand density, length, drift, parity, octaves and gradient controls. |
| `S_WipeWedge` | Wedge wipe: an angular sector with a pointiness-shaped apex grows or shrinks around a centre. |

† Requires `ec.source_at`; source-only for now.
