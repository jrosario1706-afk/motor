# motor
ftcdecode motor



package org.firstinspires.ftc.teamcode.mechanisms;

import com.qualcomm.robot.hardware.DcMotor;
import com.qualcomm.robot.hardware.HardwareMap;

public class LinearSlide {

    private DcMotor slideMotor;

    public void init(HardwareMap hwMap) {
        slideMotor = hwMap.get(DcMotor.class, "motor");

        slideMotor.setMode(DcMotor.RunMode.STOP_AND_RESET_ENCODER);
        slideMotor.setMode(DcMotor.RunMode.RUN_USING_ENCODER);

        slideMotor.setZeroPowerBehavior(DcMotor.ZeroPowerBehavior.BRAKE);
    }

    public void goToPosition(int ticks, double power) {
        slideMotor.setTargetPosition(ticks);
        slideMotor.setMode(DcMotor.RunMode.RUN_TO_POSITION);
        slideMotor.setPower(power);
    }

    public boolean isBusy() {
        return slideMotor.isBusy();
    }

    public void stop() {
        slideMotor.setPower(0);
    }
}

