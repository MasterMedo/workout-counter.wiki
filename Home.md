Welcome to the workout-counter wiki!

Here, you can find detailed information about the project and how it was created.

High level ideas:
- detect optical flow ([LK](https://en.wikipedia.org/wiki/Lucas%E2%80%93Kanade_method) or [GF](https://www.diva-portal.org/smash/get/diva2:273847/FULLTEXT01.pdf)) and find repetitions in directed vector flow using the [running average](https://en.wikipedia.org/wiki/Moving_average)
- detect body parts using [MoveNet](https://www.tensorflow.org/hub/tutorials/movenet)
  - classify the movement by exercise (create a neural net)
  - find repetitive movement (savitsky-golay + filter on topographic prominence)
  - count the repetitions