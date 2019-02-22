# kill och killall

## Vad använder man kill och killall till

Man använder kill och killall för att stänga av program i bash.

## killall

killall stänger av alla program som man väljer utan att fråga.  

* killall -KILL [program namn]

Man kan använda SIGKILL som bättre avslutar specifika program.  

* killall -SIGKILL [program namn]


## kill

kill stänger av specifika program med hjälp av deras PID (Process ID).

* kill -KILL [PID]

