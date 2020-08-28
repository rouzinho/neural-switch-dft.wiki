# Balancing Exploration and Exploitation : A Neurally Inspired Mechanism to Learn Sensorimotor Contingencies

## Architecture Design

![](https://raw.githubusercontent.com/rouzinho/neural-switch-dft/master/architecture_figure.png)

## Cedar

### Loading the plugins

Before launching the cedar files, you have to load different plugins (All details are within each of the github's plugins webpage) :

[Ros Init Plugin](https://github.com/rouzinho/RosInitCedar)
Ros script to launch before starting the experiment

[Slow Boost](https://github.com/rouzinho/SlowBoost)

[Encoder](https://github.com/rouzinho/EncoderDft)
To get the encder value of the arm

[Motor](https://github.com/rouzinho/Motor.git)
To publish on a motor topic

[Ros Subscriber](https://github.com/rouzinho/RosSubCedar)
To receive datas from the motion detector.

[Reward Peak](https://github.com/rouzinho/RewardPeak)
Create a Gaussian function centered at the current arm position with an amplitude corresponding of the visual value (from the motion detector)

[Motion Detector](https://github.com/rouzinho/MotionDetector)
The motion detector is a simple python script, it has to be running on the computer running the robot. The script send Float64 over ROS.

### Running the architecture

First  start the RosInit script (described inside the RosInit github).

Once all plugins are loaded, open one of the architecture file (.json).

The complete set of parameters can be found within the architecture files. Just click on any widget to check them.

Some of the 1D to 2D projections are marked as red at the beginning (software bug) , this is because you need to run the architecture quickly (1 sec is enough).

So, click on run and pause it after 1 second. Don't bother with error message you could have. Then, you just have to reset the projections :

- The projection from RewardPeak projects on dimension 1 to the action/state field, the projection from motor states project on dimension 0.
- The projection of the encoder projects on dimension 0.

After an exploration, you can simply save the memory trace by saving the serializable data (included in Cedar) that you can load it after in the exploitation file.


Feel free to open an issue if something unexpected happen.

