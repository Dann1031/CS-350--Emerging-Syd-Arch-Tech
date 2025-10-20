# CS-350--Emerging-Sys-Arch-Tech

# Summarize the project and what problem it was solving.
This project involved designing and implementing an embedded thermostat system using a Raspberry Pi. The goal was to create a functional state machine that could monitor temperature, display system data on an LCD, and control heating and cooling states automatically based on user-defined thresholds. The thermostat needed to transition between states such as Idle, Heating, and Cooling while maintaining temperature stability. The project demonstrated how embedded systems can automate environmental control processes efficiently using sensors, GPIO interfaces, and real-time decision-making logic.

# What did you do particularly well?
I implemented the state machine logic cleanly and ensured smooth transitions between operational states. I also organized my code into clear, modular sections that handled input, display output, and device control separately. Additionally, I integrated the LCD display successfully to show real-time data such as temperature and system status, which provided a professional user interface for the embedded system.

# Where could you improve?
One area of improvement would be fine-tuning the LCD display output to ensure that data formatting remains stable across all states, especially when sensor readings update rapidly. I could also improve the way the program handles unexpected sensor or hardware errors by adding more robust exception handling and recovery logic. Finally, future versions could include a user interface for adjusting thresholds directly on the device instead of through code changes.

# What tools and/or resources are you adding to your support network?
I learned to use tools such as the Raspberry Pi GPIO library (gpiozero), the Adafruit LCD library, and Python’s PWM and sensor modules. I also relied on datasheets, Raspberry Pi pinout documentation, and embedded systems reference materials. Online forums, the Raspberry Pi community, and GitHub repositories were valuable for troubleshooting and comparing implementations.

# What skills from this project will be particularly transferable to other projects and/or course work?
The skills gained in this project—especially implementing a state machine, integrating hardware components through GPIO, and managing sensor input/output—are highly transferable to other embedded systems and IoT projects. The use of modular code design, real-time feedback loops, and hardware/software integration will also be valuable in robotics, automation, and networked device programming.

# How did you make this project maintainable, readable, and adaptable?
I structured the code with clear functions for each subsystem (input, logic, and output), added descriptive comments, and used meaningful variable names to improve readability. Constants such as temperature thresholds and GPIO pin assignments were defined at the top for easy modification. The state machine design makes the project adaptable—new states or features (like fan control or Wi-Fi connectivity) can be added with minimal restructuring. This modular approach ensures that the project can be expanded or reused for future embedded applications.
