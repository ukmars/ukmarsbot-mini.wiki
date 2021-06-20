-	4 wheels
     OK

- 2 motors: spec: xxxx
    Mk6-4.5 are very common. Other 6mm motors may work. These are a well-known choice. It may be possible to get suitable motors (and gears) from a mini servo.
      https://www.didel.com/Pager.html
      http://indoor-airplane-world.com/?pid=3193851
      https://www.homefly.com/reference/Electric%20motors.htm

 -	2 encoders @ x resolution
    The MA702 is a good choice and gives 4096 counts per rotation. Suitable for mounting on the output drive shaft to give about 100 counts per mm
      https://www.monolithicpower.com/en/ma702.html

 -	2 front, 2 wall sensors
    Sufficient for the maze solver

 -	Min x bytes of RAM
 -	Min y byes of Flash
    STM32F413CH is a prime choice here. 48 pin UFQFPN so harder to mount.
      https://www.st.com/en/microcontrollers-microprocessors/stm32f413ch.html
    Other leaded parts (LQFP48) are available but any gyro will be leadless anyway.

 -	Bluetooth serial built in?
    if you can find a small enough BT device, I would like to see it. Options like the ESP32 may have disqualifying characteristics like poor ADC.

 -	optional: gyro & accel.
    Essential for best performance. Arguably the hardest part for inexperienced users to solder. This plus a leadless processor may mandate pre-assembled boards anyway. Common choice is the MPU6500. Soon to be EOL I believe:
      https://invensense.tdk.com/products/motion-tracking/6-axis/mpu-6500/
    The ICM-2060x series are often used not but reportedly may have poorer noise performance.
      https://invensense.tdk.com/products/motion-tracking/6-axis/

 -	optional: minature buzzer?
    Probably a luxury if board space gets tight. Nice to have though.

 -	What programming method?
    I would want SWD for speed and flexibility. Only three wires needed. Can be used for Serial as well. Programmers/debuggers are inexpensive and easy to find. ST processors also offer serial bootloaders so a three-wire serial port is a good thing. External Power could be used for in-circuit charging while connected over an umbilical to the host. Small enough connectors can be a pain but can almost certainly be purchased pre-assembled.

 -	What wheel size / sizes?
 -	Tyres?

        See my earlier email the most common option for readily available parts is 1/43 scale racers. Particularly the dNano series from Kyosho. The overall OD is about 12-16mm or so. Actually, supply can be a thing. I buy from Japan direct. The tyres are still about £5 a pair though! I am not aware of any other standards at this scale.
        http://www.rcparts.eu/spare-parts/kyosho-dnano/tyres-and-rims.html

 -	Motor Driver

        Plenty of options. Dual-channel H-bridge with phase enable drive. Likely to be a leadless package.

 -	Dimensions
    Max 50mm long by 40mm wide

 -	Performance
    Possibly 6000 mm/s/s acceleration and 4000mm/s velocity?
    Not at all sure really

 -	Development environment and/or SDK
    Probably the STM32 Cube stuff. It will build in VSCode and the STM32CubeIDE (eclipse really).
    It is the most widely described option with plenty of resources online.

 -  onboard ui
    reset button
    At least one user button
    LEDs on all unused pins :)
