# 🛠️ FRC Code Naming Conventions

This document outlines recommended naming and structuring conventions for FRC robot code. Following these guidelines helps make your code:

- **Readable:** Anyone on the team can quickly understand what a variable, class, or command does.  
- **Maintainable:** Makes debugging and future modifications easier.  
- **Consistent:** Ensures everyone on the team follows the same patterns, reducing confusion.  
- **Descriptive:** Prevents cryptic names and “magic numbers” that hide important information.  

These conventions cover three main areas:  

1. **🤖 General Coding Principles** - General naming conventions
1. **🔧 Hardware Naming** – Naming motors, sensors, and other robot hardware.  
2. **💻 Command Naming** – Naming commands and command groups for robot actions.  
3. **🧩 Subsystem Naming** – Naming subsystem classes and instances that represent mechanisms.

<details>
<summary> 🤖 General Coding Principles </summary>

### Be descriptive not cryptic
- ✅ `leftShooterMotor`  
- ❌ `lsm` or `m1`  

### Use consistent case styles
- **Camel Case** → for variables and methods  
  - Example: `shooterSpeed`, `driveWithJoysticks()`  
- **Pascal Case** → for classes  
  - Example: `Drivetrain`, `ShooterSubsystem`  
- **ALL_CAPS** → for constants  
  - Example: `MAX_RPM`, `DRIVE_DEADBAND`  

### Avoid magic numbers
- ✅ `DRIVE_GEAR_RATIO = 10.71`  
- ❌ `motor.set(0.726)` (where does that number come from?)  

### Keep units in the name (if important)
- ✅ `armPositionDegrees` or `driveSpeed_mPs`  
- ❌ `armPosition` (ambiguous: ticks? degrees? meters?) 
</details>

---

<details>
<summary> 🔧 Hardware Naming Principles </summary>

### Match the robot mechanism
- ✅ `intakeMotor`, `climberPiston`, `gyroSensor`  
- ❌ `motor1`, `solenoidA`  

### Use left/right or front/back consistently
- ✅ `leftDriveMotor`, `rightDriveMotor`  
- ✅ `frontLeftSwerve`, `rearRightSwerve`  
- ❌ `driveMotorA`, `swerve2`
</details>

---

<details>
<summary> 💻 Command Naming Principles </summary>

### Use verbs, since commands represent actions
- ✅ `DriveWithJoysticks`, `ShootBall`, `RaiseArm`  
- ❌ `JoystickDrive`, `BallShooter`, `ArmControl`  

### For groups, describe the flow
- ✅ `Auto3PieceBalance` (SequentialCommandGroup)  
- ✅ `IntakeWhileDriving` (ParallelCommandGroup)  
</details>

---

<details>
<summary> 🧩 Subsystem Naming Principles </summary>

## Subsystem classes should be nouns, describing the mechanism
- ✅ `Drivetrain`, `Shooter`, `Arm`, `Intake`  
- ❌ `DriveBaseCode`, `ShootStuff`  

## Instance names should be lowercase versions
- ✅ `private final Shooter shooter = new Shooter();`  
- ❌ `Shooter1 = new Shooter();` 
</details>