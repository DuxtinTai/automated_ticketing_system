# Automated Ticketing System

## Using the archived workflow

The [v2 Python script](德安航空自動訂票程式v2.py) uses Selenium with Chrome. The [Windows executable](德安航空自動訂票程式v2.exe) and its [_internal runtime](_internal/) are provided together. The [earlier Python version](德安航空自動訂票程式.py) is also available.

1. The console asks for route, party size, travel date and flight number.
2. The script opens the airline website, searches for the selected flight and attempts to select it.
3. After it clicks the site's confirmation control, the script prints `訂票成功！`. Check the airline's own booking confirmation before closing the session. The console message records the script reaching that step.

The interaction depends on the airline's page layout. This repository documents the captured workflow; a current-site compatibility test date is unavailable.


The Automated Ticketing System for DailyAir in Taiwan:

This project involves developing an automated ticketing system to streamline and enhance the ticket booking process for DailyAir, a regional airline in Taiwan. This system is designed to improve operational efficiency and elevate customer satisfaction. Through this project, I have demonstrated my expertise in software development, automation, and user experience design.
