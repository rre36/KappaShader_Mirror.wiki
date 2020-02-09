#### This chart is supposed to give you a rough overview about the performance you can expect with your GPU at a given resolution

The GPUs are grouped into performance classes to keep things reasonably tidy. The given GPU's are just example to make it easier to estimate the performance.

The fist chart is showing dedicated GPUs. The second one accomodates integrated Graphics like Intel HD.

There are usually two fps values given, one for Kappa Lite and one for the regular Kappa version. Both numbers are measured with default settings.

The values are valid for Kappa 2.x.
***

| Performance Class/Resolution | 720p | 1080p | 1440p | 2160p |
| --- | --- | --- | --- | --- |
| High-End '19 (RTX 2080S)<br>Enthusiast '18 (RTX 2080Ti) | n. A. | n. A.| 120+ **/** 85+ | 90+ **/** 55+ |
| Mid-High-End '19 (RX 5700XT, RTX 2070S)<br>Enthusiast '17 (GTX 1080Ti) | n. A. | n. A.| n. A. | n. A. |
| Performance '19 (RX 5700, RTX 2060)<br>High-End '17 (Vega 64, GTX 1080) | n. A. | n. A. | 65+ **/** 45+ | 40+ **/** 25+ |
| Midrange '19 (GTX 1660S)<br>Enthusiast '15 (GTX 980Ti) | n. A. | 90+ **/** 50+ | n. A. | n. A. |
| Midrange '17 (RX 580, GTX 1060)<br>High-End '14 (Fury X, GTX 980) | n. A. | n. A.| n. A. | n. A. |
| Budget '19 (GTX 1650)<br>Performance '14 (GTX 970) | n. A. | n. A.| n. A. | n. A. |
| Budget '17 (GTX 1050) | n. A. | n. A.| n. A. | n. A. |

***

| iGPU/Resolution | 720p | 1080p |
| --- | --- | --- |
| Intel GT2<br>(U)HD 520/530/620/630 | n. A. | n. A.|
| Intel GT3e<br>Iris 540/550/640/650 | n. A. | n. A.|
| Intel G1<br>Ice Lake UHD Graphics | n. A. | n. A.|
| Intel G4<br>Ice Lake Iris Plus | n. A. | n. A.|
| Intel G7<br>Ice Lake Iris Plus | n. A. | n. A.|
| AMD Vega 3 | n. A. | n. A.|
| AMD Vega 6/8 | n. A. | n. A.|
| AMD Vega 9 | n. A. | n. A.|
| AMD Vega 10/11 | n. A. | n. A.|

***

#### Testing methodology

Performance testing is done using default settings, 10-12 render distance (depending on the cpu used to avoid bottlenecking), unlimited fps and while standing still to avoid chunkloading to influence the measured gpu performance.
The view should contain at least 1/3 of terrain. The suggested daytime is 4000 due to some slight performance changes caused by the variable sun angle over the course of the day. The performance test should be done over a time of 30 seconds after chunkloading has completed. Additionally it is suggested to turn around to make sure that the full shadowmap is being rendered. Make sure that the render resolution matches the given resolution you want to test.
A untouched and perhaps freshly generated map is suggested, ideally testing is done when having a regular forest biome or a plains biome with a forst in view to represent the average map.
