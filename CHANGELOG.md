# EasySwerve Java Template Changelog

## [2027.0] - Unreleased

- Updates project for 2027 WPILib beta (GradleRIO 2027.1-1.0-beta, REVLib 2027.0.0-beta-1, Java 25)
- Updates to the 2027 `org.wpilib` packages, Systemcore deploy target, `XboxController` and `Utility` mode (formerly `Test`)
- Moves `RobotContainer` creation from `robotInit()`, which no longer exists, to the `Robot` constructor
- Uses `CANPort` for the SPARK MAX CAN bus instead of an integer bus ID
- Replaces the ADIS16470 IMU with the Systemcore `OnboardIMU`
- Renames swerve module "states" and "speeds" to "velocities" to match WPILib 2027 (`SwerveModuleVelocity`, `ChassisVelocities`, `kMaxVelocityMetersPerSecond`)
- Removes encoder position and velocity conversion factors, which no longer exist in REVLib 2027; SPARK encoders now report native units (rotations and RPM), and `EasySwerveModule` converts readings and setpoints using new constants in `ModuleConstants`
- Updates kV for the drive motor to volts per motor RPM and the turning PID wrap range to 0-1 rotation to match native units
- Scales the drive and turning P gains to native units so they act the same as in 2026
- Uses `apply(EncoderPreset.kREV_ThroughBoreEncoderV2)` for the absolute encoder preset
- Discretizes chassis velocities using the robot loop period and cosine-scales module velocities for smoother driving
- Removes the example trajectory-following autonomous, since `SwerveControllerCommand` and `TrajectoryGenerator` are not available in WPILib 2027; autonomous now stops the robot

## [2026.0] - 2026-01-10

- Initial release of EasySwerve Java template
