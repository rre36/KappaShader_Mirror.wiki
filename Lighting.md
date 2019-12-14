#### Shadow Resolution (default 2560)

This is the resolution used to render the shadowmap. Higher values result in sharper/less pixelated shadows but may reduce the performance.

#### HQ Filtering (default On, default Off in Kappa Lite)

This uses a higher quality filter to soften the shadows, at a slight performance cost.

#### Underground Light Leak "Fix" (default Off)

This enables the so called "Fix" for underground light leaking. The downside of this is that sunlight shining into caves is no longer possible at all with this enabled.

***

### **Effects**

#### Ambient Occlusion (default On)

This enables or disables shader based ambient occlusion that darkens corners and similarly occluded areas to give the scene more depth.

#### Global Illumination (default On, not available in Kappa Lite)

This enabled or disables the usage of Global Illumination based on the RSM approach. The implementation is based on raspberry by rutherin ([Link](https://www.patreon.com/user?u=12731730)).

#### Iterations (default 24)

This controls the amount of iterations used to calculate the global Illumination. Higher values result in less noisy results, but at the cost of reduced performance.

#### Scale (default 64.0)

This controls the maximum radius that the global illumination can affect. Larger values let the bounced light affect objects that are further away, but also have a negative effect on performance.

***

### **Lights**

#### Sun Illumination (default 1.0)

This controls the overall brighntess of the sun and sunlight.

#### Moon Illumination (default 1.0)

This controls the overall brightness of the moon and moonlight.

#### Blocklight Luma (default 1.0)

This controls how bright light emitted by block is.

#### Blocklight Temperature (default 2000.0)

This controls how warm the blocklight appears. 6500.0 results in a white light with higher values giving colder and lower values giving warmer colors.

#### Minimum Light (default 0.2)

This controls the minimum ambient light that is present in order to ensure that there is still enough visibility in dark areas like caves for regular gameplay.
