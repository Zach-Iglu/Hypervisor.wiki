# Abstract
Hardware Testbeds (HWTs) differ from Software Testbeds (SWTs) by having flight-hardware connected. This usually means a real Generic Spaceborne Processor (GSP) and Mission Processor (MP) are connected to the HWT itself. For the case of HWT4, there are dual MP's. There can be more than just the GSP and MP processors installed on the system, but any less would be considered a SWT. This page describes the process and layout to successfully configure a HWT using the Hypervisor.

# Network Map
Before we begin, it is important to understand what is all hooked up to the HWT. The 'HWT' itself is simply the 'Spacecraft', and we use a ground control system (iTACS or ASIST) to communicate to it (Commanding and Telemetry).