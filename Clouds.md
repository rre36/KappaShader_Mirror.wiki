#### Volumetric Clouds (default On)

This setting enables or disables the raymarched volumetric clouds.

#### Samples (default 40 on regular Kappa, 50 on Kappa Lite)

This setting controls the amount of iterations used to compute the clouds. Higher values result in better quality clouds but at a noticable performance cost.
The amount of iterations used here only is an average in reality since an adaptive amount of iterations is used based on the distance to the camera. This is being done to improve the overall quality, especially on far clouds, without having to compromise on performance.
Kappa Lite uses a higher amount of iterations by default due the fact that the clouds are being rendered in a lower resolution. Thus more iterations are required to eliminate visible noise.

#### Altitude (default 2000.0)

The starting altitude of the volumetric clouds can be controlled with this setting.

#### Thickness (default 6000.0)

The maximum depth or thickness of the volumetric clouds can be controlled with this setting.

#### Gaussian FIltering (default Off)

This enables the use of a gaussian filter when scaling the clouds up from the internal rendering resolution. It can be enabled to eliminate remaining noise, but since the there is nearly no noise visible without it is disabled by default.

***

#### Planar Clouds (default On)

This setting enables or disabled the planar (2D) cirrus clouds.

#### Altitude (default 14000.0)

The altitude of the planar clouds can be controlled with this setting.

#### Thickness (default 2500.0)

The maximum depth of thickness of the planar clouds can be controlled with this setting. This only affects the lighting calculation.

***

#### Cloud Godrays (default On, only available in regular Kappa)

This effect uses screen space godrays to simulate crepuscular rays caused by the clouds in the sky.

#### Samples (default 12)

This controls the amount of iterations used to compute the godrays. Higher values result in better quality at the cost of performance.

#### Length (default 1.0)

This setting controls the length of the cloud godrays.

#### Density (default 1.0)

This controls the overall density or intensity of the cloud godrays.
