# What is Shrike-lite?

- What is an MCU (RP2040)?
  - Things you can do with Shrike-lite’s MCU
  - References regarding applications
- What is an FPGA?
  - Explanation of what MCUs are internally
  - Explanation of basic semiconductor circuits (internally)
  - Explanation of what an FPGA is
    
      If you’ve gone through the earlier details on how internal circuits work for most types of logic chipsets used around the world, the following section will be easier to understand.
    
       - FPGAs were invented by the founders of **Xilinx** ( Ross Freeman, Bernard Vonderschmitt, and James Barnett )** with the purpose of prototyping chipsets. Back in the 1980s, when complex simulation tools didn’t exist and the initial cost of chip fabrication was rising, verifying logic circuits became difficult. Imagine hand-drawing thousands of wires and transistors that connect with each other — the pain of verifying every single connection was immense. The chances of failure were high without proper verification methods; even one mismatch in those connections could break the entire circuit. You could only find out whether it worked after prototyping it through machines, which incurred both cost and time. 

       - Computers back then were nowhere near as powerful as they are today, so only basic verifications could be done with simple programs. To overcome this, the industry started developing creative ways to check whether a design actually worked, using **Programmable Logic Arrays (PAL, PLA, GAL)**. There were no standard versions of these devices yet — it was somewhat like the AI hardware landscape today, with many companies developing various mechanisms. That’s when **FPGAs** came into the spotlight.

      - The concept of an FPGA was a huge breakthrough in the ASIC prototyping and digital design industry — a masterstroke that accelerated the entire field by several folds. The idea itself remains highly fascinating even today.


  
  - Use cases of an FPGA
- What can be done with the combination of MCU ↔ FPGA on Shrike-lite
- Broader scope of Reconfigurable Computing with Vicharak