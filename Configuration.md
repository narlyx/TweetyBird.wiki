# Note
With the new version of TweetyBird, all calculations related to position and movement have been separeated from the main calculations and need to be selected durring initialization. You can write your own classes or used the provided fully functional "examples" designed for FTC robots.

# Setup and Configuration
### 1.0 Importing
To import TweetyBird you simply need to add the following to the top of your Java file after the package definition:
```
import dev.narlyx.tweetybird.TweetyBird;
```

### 1.1 Building
TweetyBird utilises Java's builder pattern, you can learn more about it <a href="https://www.geeksforgeeks.org/builder-pattern-in-java/">here</a>.

Add the following lines into your code:
```java
TweetyBird tweetyBird;

tweetyBird = new TweetyBird.Builder()
    // Your configuration options here
    .build();
```

### 1.2 Configuration
Please reference the "Method Summary" of TweetyBird.Builder's Java Doc page for a list of required and optional configuration options for the builder, this page can be found <a href="https://narlyx.github.io/TweetyBird/dev/narlyx/tweetybird/TweetyBird.Builder.html">here</a>.

An example configuration for FTC could look like this (do not use this configuration, it contains imaginary values):
```java
TweetyBird tweetyBird;

tweetyBird = new TweetyBird.Builder()
    .setOdometer(someOdometerClassCreatedAbove)
    .setDriver(someDriverClassCreatedAbove)
    .setMinimumSpeed(0.5)
    .setMaximumSpeed(1)
    .build();
```

You might be noticing that there are two required classes called "odometer" and "driver", these are the classes that control and take input from your bot. To allow TweetyBird to work on as many different types of robots as possible, we have allowed the user to either use a premade class designed for FTC or make their own class custom fitted for their own robot, all of this is documented below!

# Odometers
TweetyBird's odometer interface is required for operation and provides input to TweetyBird about your robots current position in an X, Y, and Z format. You can either use a premade example included TweetyBird or create your own to custom fit your robot. Keep in mind all example classes are run independently from TweetyBird, and can even be used without TweetyBird for positioning!

## ThreeWheeled
ThreeWheeled is an odometer included with TweetyBird designed for FTC robots with three points of tracking. Two encoders positioned on the left and right side of the bot facing parallel to the robot, and a third encoder perpendicular to the robot. This configuration allows for accurate tracking of your robots position without the use of an IMU.
### 1.0 Importing
To import ThreeWheeled odometer, simply add the following to the top of your Java file after the package definition:
```
import dev.narlyx.tweetybird.Odometers.ThreeWheeled;
```

### 1.1 Building
ThreeWheeled odometer also utilises Java's builder pattern and can be built like this:
```java
ThreeWheeled odometer;

odometer = new ThreeWheeled.Builder()
    // Your configuration options here
    .build();
```

### 1.2 Configuration
Please reference the "Method Summary" of ThreeWheeled.Builder's Java Doc page for a list of required configuration options for the builder, this page can be found <a href="https://narlyx.github.io/TweetyBird/dev/narlyx/tweetybird/Odometers/ThreeWheeled.Builder.html">here</a>.

An exmaple configuration for FTC could look like this (do not use this configuration, it contains imaginary values):
```java
ThreeWheeled odometer;

odometer = new ThreeWheeled.Builder()
    .setEncoderTicksPerRotation(2000) // How many times your encoder will count per one revoution
    .setEncoderWheelRadius(1.8) // The radius of your encoder wheel
    .setMiddleEncoderOffset(10) // Distance forward or backward from your center of rotation, positive is forward while negative is backwards
    .setSideEncoderDistance(10) // Distance between your two side encoders
    .setLeftEncoder(someMotor) // Motor where your encoder is pluged in
    .setRightEncoder(someMotor) // Motor where your encoder is pluged in
    .setMiddleEncoder(someEncoder) // Motor where your encoder is pluged in
    .setFlipMiddleEncoder(true) // Reversing the direction of your middle encoder
    .build();
```

Keep in mind that the odometer class should be reading that the left and right encoder should be counting positive when the robot is pushed forward, and the middle encoder should be counting positive when the bot is pushed to the right.

## Custom
A custom odometer class may be required for TweetyBird if you do not have what is required for any of the examples or your robot is not a part of FTC, thankfully, we belive we made it pretty easy to create your own to use with TweetyBird!

Here is an example of how you can create a custom odometer class:
```java
class MyCustomOdometer implements TweetyBird.Odometer{
    @Override
    public double getX() {
        return 0; // Calculations for the X position of your robot
    }

    @Override
    public double getY() {
        return 0; // Calculations for the Y position of your robot
    }

    @Override
    public double getZ() {
        return 0; // Calulations for the Z position of your robot
    }

    @Override
    public void resetTo(double x, double y, double z) {
        // Code to reset your positioning values
    }
}
MyCustomOdometer myOdometer = new MyCustomOdometer();
```

# Drivers
TweetyBird's driver interface is required for operation and acts as a output layer for TweetyBird allowing you to control your robot using X, Y, Z, and speed values. You can either use a premade example included TweetyBird or create your own to custom fit your robot. Keep in mind all example classes are run independently from TweetyBird, and can even be used without TweetyBird for movement!

## Mecanum
Mecanum is a driver included with TweetyBird designed for FTC robotics with a macanum based drivetrain using 4 DcMotors.
### 1.0 Importing
To import Mecanum driver, simply add the following to the top of your Java file after the package definition:
```
import dev.narlyx.tweetybird.Drivers.Mecanum;
```

### 1.1 Building
Macanum driver also utilises Java's builder pattern and can be built like this:
```java
Mecanum driver;

driver = new Mecanum.Builder()
    // Your configuration options here
    .build();
```
### 1.2 Configuration
Please reference the "Method Summary" of Mecanum.Builder's Java Doc page for a list of required configuration options for the builder, this page can be found <a href="https://narlyx.github.io/TweetyBird/dev/narlyx/tweetybird/Drivers/Mecanum.Builder.html">here</a>.

An exmaple configuration for FTC could look like this (do not use this configuration, it contains imaginary values):
```java
Mecanum driver;

driver = new Mecanum.Builder()
    .setFrontLeftMotor(robotConfiguration.frontLeftMotor) // Front left motor instance
    .setFrontRightMotor(robotConfiguration.frontRightMotor) // Front right motor instance
    .setBackLeftMotor(robotConfiguration.backLeftMotor) // Back left motor isntance
    .setBackRightMotor(robotConfiguration.backRightMotor) // Back right motor isntance
    .build();
```

Make sure that your motors are configured towhere if you apply positive power (anything above 0) the will spin in the forward direction of the robot.

## Custom
A custom driver class may be required for TweetyBird if you do not have what is required for any of the examples or your robot is not a part of FTC, thankfully, we belive we made it pretty easy to create your own to use with TweetyBird!

Here is an example of how you can create a custom odometer class:
```java
class MyCustomDriver implements TweetyBird.Driver{
    @Override
    public void setHeading(double axial, double lateral, double yaw, double speed) {
        // Your code here to parse and execute these values
    }

    @Override
    public void stopAndHold() {
        // This method should completly stop the robot, TweetyBird will call this when coming to a complete stop
        // You do not need to add functioanlity to this method, it is purely a hook for extra actions
    }
}
MyCustomDriver myDriver = new MyCustomDriver();
```
