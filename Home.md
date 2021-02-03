Welcome to the Home-Power-Monitor wiki! Now including Logging the level of a 22000 litre water tank. Level measured with a 4-20mA device, read into an Arduino 1-5v pin and scaled 0-100%.

Next step is to monitor for a dropping level over 3 hours and raise an alarm. Buzzer, SMS ??

Outstanding issues

Scaling not sure scaling is correct - need to zero transmitter and see what returns.
Code for trend display still required, outputting a csv file to sd card at present. Need to check if xml formatted file would be better?? Would I be able to read it directly without importing to excel (linux Open Office)