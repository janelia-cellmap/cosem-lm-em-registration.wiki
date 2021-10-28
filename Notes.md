# Notes

## 2021-Oct-28

with Marwan

* Figure out the axis permutation
* Make judgement about manual pre-processing
   * for example, draw mask

* Automatically downsample the mito predictions
* decide which is the target and which is the moving
  * is the light moving to em, or em to light
* run elastix
  * with several sets of parameters
  * look at all the results, pick the best one
  * ( next time show example of comparing registration results )

* Marwan idea
   * pick 30% of the image, register that and have the last 70% "follow" the registered part

* decide whether its good enough
  * and if not manually fine tune

* maybe have bigwarp and bdv be able to read elastix transforms