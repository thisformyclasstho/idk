# using locorobo, we coded it to be able to transverse through a maze, my speed was 14 seconds. It prevents wall collisions and detects clear pathways


# Module Imports
from LocoXtreme import Connection
from LocoXtreme import LocoXtreme
from LocoXtreme import MotorDirection as MD
from LocoXtreme import Data
from LocoXtreme import WaitType as WT
from LocoXtreme import Song
from LocoXtreme import Note
import time

stop_cm = 19.0 #stop distance, when 19cm away from wall it will stop
emptyspace_cm = 23.5 #if something is within 23.5 cm it will see it as a blocked pathway
fwd_spd = 1 #foward speed, its maxxed
turn_speed = 1 #speed of turn, maxxed
turn_angel = 88 #angel it turns at, it was lower to compensate for extra wide turn

l_wheel_spd = 2.00 #speed of left wheel
r_wheel_spd = 2.035#speed of right wheel, increased to compensate for speed difference

#colors RBG
color_modes = {
    "clear": (0, 255, 0),       #green when coast is clear
    "wall": (255, 0, 0),    #red when stopping or blocked
    "turn_right": (0, 0, 255),  #blue light turning right
    "turn_left": (255, 165, 0)  #yellow light to signal turn left 
}

#makes LEDs to be accurate with never stoping movement 
def set_led_mode(bot, mode):
    r, g, b = color_modes.get(mode, (0, 0, 0)) #obtain color
    try:
        bot.set_lights(r, g, b) #enforces rbg color values
        bot.sync_lights()
    except Exception as err:
        print("light warning:", err) #if light change fails, gives warning too

#doesn't allow motor to pass cap so it doesn't fail
def limit_power(val):
    return max(0.0, min(1.0, val))

#brakes/stops the wheels
def stop_wheels(bot):
    bot.move(MD.FORWARD, MD.FORWARD, 0.0, 0.0, False)

#drives straight, uses wheel speed compensation 
def drive_fwd(bot, spd=fwd_spd):
    left_p = limit_power(spd * l_wheel_spd) #left motor speed calculation
    right_p = limit_power(spd * r_wheel_spd)#right Motor speed calculation
    bot.move(MD.FORWARD, MD.FORWARD, left_p, right_p, False)#foward

#turns rights, 88 degrees but has a wait 
def rotate_right(bot, deg=turn_angel):
    bot.setup_wait(WT.ROTATION, deg)
    bot.move(MD.FORWARD, MD.BACKWARD, turn_speed, turn_speed, True)

#turns left, 88 degrees but has a wait 
def rotate_left(bot, deg=turn_angel):
    bot.setup_wait(WT.ROTATION, deg)
    bot.move(MD.BACKWARD, MD.FORWARD, turn_speed, turn_speed, True)

#gets sensor reading and returns cm median
def read_cm(bot, count=2, pause=0.03):
    readings = []#positive distance storing
    for _ in range(count):
        try:
            d = bot.get_sensor_value(Data.ULTRASONIC) #read sensor distance
        except Exception:
            d = None #read errors are just seen as missing info
        if d is not None and d > 0:
            readings.append(float(d))#positive cm kept 
        time.sleep(pause) #stops between reads

    if not readings:
        return None #returns none if no readings found

    readings.sort() #sorts values
    return readings[len(readings) // 2] # finds median reading


connection = Connection()

connection.setup()

robots = connection.scan(4000)

robot = connection.get_robot(robots, "Carlos") #all code given by locorobo

locoxtreme = LocoXtreme(robot)

locoxtreme.connect()

locoxtreme.activate_motors()

locoxtreme.enable_sensor(Data.ULTRASONIC, 1)

time.sleep(0.4) # wait for things to proccess 

last_mode = None #stops repeating of color lights so change is visible 

try:
    while True:
        cm_now = read_cm(locoxtreme) #get filitered distance

        if cm_now is not None:
            print("Front cm:", round(cm_now, 1)) # rouding distance cm 
        else:
            print("Front cm: None (holding)")# senor has no reading available 

        if cm_now is None:
            stop_wheels(locoxtreme) #waits if spot if distance unavailable for 0.05
            time.sleep(0.05)
        elif cm_now > stop_cm: # open space is farther than stop
            if last_mode != "clear":
                set_led_mode(locoxtreme, "clear") #green light on and goes foward at 1 speed
                last_mode = "clear"
            drive_fwd(locoxtreme, fwd_spd)
        else: #something is within stop distance
            if last_mode != "wall":
                set_led_mode(locoxtreme, "wall") # red light turns on for stop
                last_mode = "wall"
            stop_wheels(locoxtreme) #stops 
            time.sleep(0.1) #waits 0.1

            try: #FIRST TRY TO TURN RIGHT FOR OPEN SPACE
                set_led_mode(locoxtreme, "turn_right")
                last_mode = "turn_right"
                rotate_right(locoxtreme, turn_angel) #turn right
                time.sleep(0.30)#wait
                right_cm = read_cm(locoxtreme)
                print("after right turn:", right_cm)

                if right_cm is not None and right_cm <= emptyspace_cm: #right still blocked, turn left
                    set_led_mode(locoxtreme, "turn_left")
                    last_mode = "turn_left"
                    rotate_left(locoxtreme, turn_angel * 2) #turns left by double the angel
                    time.sleep(0.30)#wait!

                last_mode = None #resets so next light appears
            except Exception as spin_err: 
                print("turn error (keep going):", spin_err)
                last_mode = None
                stop_wheels(locoxtreme)
                time.sleep(0.1)

except Exception as e:
    print("stoped becuse of error:", e) #error 
    try:
        stop_wheels(locoxtreme) #forces wheel stop 
    except Exception:
        pass

try:
    locoxtreme.deactivate_motors() #stops motors
except Exception:
    pass

try:
    locoxtreme.disconnect() #goodbye carlos 
except Exception:
    pass
