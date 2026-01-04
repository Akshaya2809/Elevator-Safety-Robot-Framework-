# Elevator-Safety-Robot-Framework-
This repo showcases my project i develop during my internship.
<br>
# The robot framework is readily executable.
*** Settings ***
Library    BuiltIn

*** Variables ***
${MAX_SPEED}         2.5       # m/s
${MAX_ACCEL}         1.2       # m/s²
${MAX_LOAD}          1000      # kg
${DOOR_SAFE}         CLOSED
${FIRE_SAFE}         INACTIVE
${MIN_ROPE_TENSION}  500
${MAX_ROPE_TENSION}  2000
${MAX_TEMP}          60
${VIBRATION_SAFE}    LOW

*** Test Cases ***
Check Elevator Speed
    ${speed}=    Prompt Elevator Parameter    Speed (m/s)
    Validate Elevator Speed    ${speed}

Check Elevator Acceleration
    ${accel}=    Prompt Elevator Parameter    Acceleration / Deceleration (m/s²)
    Validate Elevator Acceleration    ${accel}

Check Elevator Load
    ${load}=    Prompt Elevator Parameter    Load / Weight (kg)
    Validate Elevator Load    ${load}

Check Elevator Door Status
    ${door}=    Prompt Elevator Parameter    Door Status (CLOSED/OBSTRUCTED)
    Validate Elevator Door    ${door}

Check Elevator Fire / Smoke Status
    ${fire}=    Prompt Elevator Parameter    Fire / Smoke Status (ACTIVE/INACTIVE)
    Validate Elevator Fire    ${fire}

Check Elevator Rope Tension
    ${rope}=    Prompt Elevator Parameter    Rope / Cable Tension
    Validate Elevator Rope    ${rope}

Check Elevator Ambient Temperature
    ${temp}=    Prompt Elevator Parameter    Ambient Temperature (°C)
    Validate Elevator Temperature    ${temp}

Check Elevator Vibration
    ${vibration}=    Prompt Elevator Parameter    Vibration (LOW/HIGH)
    Validate Elevator Vibration    ${vibration}

*** Keywords ***
Prompt Elevator Parameter
    [Arguments]    ${parameter_name}
    ${value}=    Evaluate    input("Enter Elevator ${parameter_name}: ")    sys
    ${is_number}=    Run Keyword And Return Status    Should Match Regexp    ${value}    ^-?\d+(\.\d+)?$
    Run Keyword If    ${is_number}    ${value}=    Convert To Number    ${value}
    RETURN    ${value}

Validate Elevator Speed
    [Arguments]    ${speed}
    Should Be True    ${speed} <= ${MAX_SPEED}    Elevator speed exceeds safe limit!

Validate Elevator Acceleration
    [Arguments]    ${accel}
    Should Be True    ${accel} <= ${MAX_ACCEL}    Elevator acceleration/deceleration exceeds safe limit!

Validate Elevator Load
    [Arguments]    ${load}
    Should Be True    ${load} <= ${MAX_LOAD}    Elevator load exceeds rated capacity!

Validate Elevator Door
    [Arguments]    ${door}
    Should Be Equal    ${door}    ${DOOR_SAFE}    Elevator door is obstructed or open during operation!

Validate Elevator Fire
    [Arguments]    ${fire}
    Should Be Equal    ${fire}    ${FIRE_SAFE}    Fire / smoke detected! Take emergency action.

Validate Elevator Rope
    [Arguments]    ${rope}
    Should Be True    ${rope} >= ${MIN_ROPE_TENSION} and ${rope} <= ${MAX_ROPE_TENSION}    Rope / cable tension out of safe range!

Validate Elevator Temperature
    [Arguments]    ${temp}
    Should Be True    ${temp} <= ${MAX_TEMP}    Elevator ambient temperature exceeds safe limit!

Validate Elevator Vibration
    [Arguments]    ${vibration}
    Should Be Equal    ${vibration}    ${VIBRATION_SAFE}    Elevator vibration is unsafe!
