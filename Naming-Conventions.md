# 🤖 General Coding Principles

## Be descriptive, not cryptic
- ✅ `leftShooterMotor`  
- ❌ `lsm` or `m1`  

## Use consistent case styles
- **Camel Case** → for variables and methods  
  - Example: `shooterSpeed`, `driveWithJoysticks()`  
- **Pascal Case** → for classes  
  - Example: `Drivetrain`, `ShooterSubsystem`  
- **ALL_CAPS** → for constants  
  - Example: `MAX_RPM`, `DRIVE_DEADBAND`  

## Avoid magic numbers
- ✅ `DRIVE_GEAR_RATIO = 10.71`  
- ❌ `motor.set(0.726)` (where does that number come from?)  

## Keep units in the name (if important)
- ✅ `armPositionDegrees` or `driveSpeed_mPs`  
- ❌ `armPosition` (ambiguous: ticks? degrees? meters?) 

# 🔧 Hardware Naming Principles

## Match the robot mechanism
- ✅ `intakeMotor`, `climberPiston`, `gyroSensor`  
- ❌ `motor1`, `solenoidA`  

## Use left/right or front/back consistently
- ✅ `leftDriveMotor`, `rightDriveMotor`  
- ✅ `frontLeftSwerve`, `rearRightSwerve`  
- ❌ `driveMotorA`, `swerve2`