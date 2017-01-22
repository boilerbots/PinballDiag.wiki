# Welcome to the PinballDiag wiki!

This is a tool to help you walk through the Power Driver Board circuit and debug it section by section. It works best with the driver board sitting on a bench, powered by a benchtop power supply and a digital scope or logic analyzer.

The tool is pretty basic and once I got to this point I was able to fix all the problems on my driver board, so I stopped development so that I could get my machine back together again. Sorry for the shortcomings but I wrote this tool out of desperation to get a machine working that was completely wrecked.

## Using the Diagnostic tool

With the driver board hooked up to your computers parallel port, you need to at least power the 12V circuit. I used a benchtop power supply and connected leads to the +12V test point **TP5** and the GND post **TP6**. You should set a reasonable current limit to protect the board. I set my supply to 0.7A. When the board is powered up it should draw less than 0.25A.

In the tool press the **Init** button to open the parallel port on you computer. If this fails there is either a permissions problem or your parallel port isn't at the default address 0x378. You can either change your computer or fix the software.

The procedure at this point is to work your way down from top to bottom and verify the circuits are working as we move through the schematic and stimulate more of the board.

