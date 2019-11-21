*  Image based auto exposure methods (temporal and non-temporal) can get broken under certain circumstances (mainly with lower window resolutions around 720p)
   *  reloading does not fix the issue
   *  **workaround: change the auto exposure mode in the ingame settings to "Legacy"**

*  Temporal artifacting and dither patterns may occur when changing the ingame settings
   *  **workaround: resize the game window a little bit**

*  Shadow resolutions that are not a multiple of 1024 might crash/freeze on polaris first gen gpus
   * **workaround: only using exact multiples of 1024 (eg. 1024, 2048, 4096)**