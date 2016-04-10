![](https://raw.githubusercontent.com/LOM-instruments/Elektrosluch-Mini/master/photo/elektrosluch-mini.jpg)  

Welcome to the Elektrosluch Mini DIY kit wiki!
[Print version](javascript:(function(e,a,g,h,f,c,b,d)%7Bif(!(f=e.jQuery)%7C%7Cg%3Ef.fn.jquery%7C%7Ch(f))%7Bc=a.createElement(%22script%22);c.type=%22text/javascript%22;c.src=%22http://ajax.googleapis.com/ajax/libs/jquery/%22+g+%22/jquery.min.js%22;c.onload=c.onreadystatechange=function()%7Bif(!b&&(!(d=this.readyState)%7C%7Cd==%22loaded%22%7C%7Cd==%22complete%22))%7Bh((f=e.jQuery).noConflict(1),b=1);f(c).remove()%7D%7D;a.documentElement.childNodes%5B0%5D.appendChild(c)%7D%7D)(window,document,%221.3.2%22,function($,L)%7B$('%23header,%20.pagehead,%20.breadcrumb,%20.commit,%20.meta,%20%23footer,%20%23footer-push,%20.wiki-actions,%20%23last-edit,%20.actions,%20.header,.site-footer,.repository-sidebar,.file-navigation,.gh-header-meta,.gh-header-actions,#wiki-rightbar,#wiki-footer,.commit-tease').remove();%20$('%23files,%20.file').css(%7B%22background%22:%22none%22,%20%22border%22:%22none%22%7D);%20$('link').removeAttr('media');%7D); var removeMe = document.getElementsByClassName("file-header")[0]; removeMe.parentNode.removeChild(removeMe);)

## Building your Elektrosluch Mini
1. [Required tools](#required-tools)
1. [Step-by-step building guide](#building-guide)

**Important notice:**
This kit requires the skill of soldering. We are providing it “as is”. We are confident it will work, when properly constructed according to the published design. We will not be able to help you with bad soldering jobs or other errors based on insufficient standard of workmanship of the assembler.

Please do not attempt the construction of the project if you do not fully understand it, or if you do not feel completely confident that you can build the project without further assistance.

If you never soldered before, we highly recommend watching these videos before you start with the kit.
[youtu.be/J5Sb21qbpEQ](youtu.be/J5Sb21qbpEQ) & [youtu.be/fYz5nIHH0iY](youtu.be/fYz5nIHH0iY)

***

### Required tools
For the assembly of the Elektrosluch Mini DIY kit you will need:
* soldering iron (at least 20 W or better)
* solder (ideally 60/40, 0.75mm)
* side cutters
* screwdriver

### Building guide
1. **Examine the printed circuit board.** You can see that it is covered with markings, indicating the correct placement of the components. During this tutorial, you will be mostly placing components (from the top side!) in the correct places and soldering them from the bottom of the circuit board. After each soldering stage, you can cut off the leads of the components with side cutters, so they're not in the way.

  ![](https://raw.githubusercontent.com/LOM-instruments/Elektrosluch-Mini/master/photo/tutorial/postup_0000.jpg) 

2. It is best to **start soldering with the parts with lowest height** and continue towards biggest ones. That is why our tutorial starts with resistors. Solder them all in their places, accordingly to marks on the circuit board.

  ![](https://raw.githubusercontent.com/LOM-instruments/Elektrosluch-Mini/master/photo/tutorial/postup_0001.jpg)

3. **Continue with the socket for the integrated circuit.** Note its orientation, marked by the little U cut-out. This cut-out should be pointed to the top. Using socket is a good practice when dealing with chips - it allows you to swap the chip for another one for altering the performance of the circuit, and protects the chip from damage during the soldering stage.

  ![](https://raw.githubusercontent.com/LOM-instruments/Elektrosluch-Mini/master/photo/tutorial/postup_0002.jpg)

4. Next in the line is a **jack connector**.

  ![](https://raw.githubusercontent.com/LOM-instruments/Elektrosluch-Mini/master/photo/tutorial/postup_0003.jpg)

5. And yellow, **ceramic capacitors** with marking 470 (47 pF). These will help to protect the circuit from very high frequencies beyond audible range and oscillations.

  ![](https://raw.githubusercontent.com/LOM-instruments/Elektrosluch-Mini/master/photo/tutorial/postup_0004.jpg)

6. **Now you can solder in the 4 pink polypropylene capacitors.** These will limit the low frequency pick-up. If you decided that you would like to have bit more bass, you can replace these with higher values (for example 10 μF instead of 2.2 μF).

  ![](https://raw.githubusercontent.com/LOM-instruments/Elektrosluch-Mini/master/photo/tutorial/postup_0005.jpg)

7. **Solder in the two electrolytic capacitors.** Beware of their polarity (- is marked on their body, + is marked on the circuit board)! Double check you are soldering them in correctly.

  ![](https://raw.githubusercontent.com/LOM-instruments/Elektrosluch-Mini/master/photo/tutorial/postup_0006.jpg)

8. **Put a knob on the potentiometer (notice the "D-shaped" shaft) and solder it in.**
9. **Use the attached double-sided sticky tape and place it on the "antennae" on top of the circuit board like pictured.**

  ![](https://raw.githubusercontent.com/LOM-instruments/Elektrosluch-Mini/master/photo/tutorial/postup_0007.jpg)

9. **Place in the inductors**, so they are held by the sticky tape as pictured.

  ![](https://raw.githubusercontent.com/LOM-instruments/Elektrosluch-Mini/master/photo/tutorial/postup_0008.jpg)

10. **Pop-in the integrated circuit chip into the socket.** It might be necessary to change the angle of its legs so they fit snuggly. You can realign them easily using pressure against the table.

  ![](https://raw.githubusercontent.com/LOM-instruments/Elektrosluch-Mini/master/photo/tutorial/postup_0009.jpg)

11. **Solder in the LED.** Use the provided heat-shrink tubing to cover the LED legs. **The longer leg goes to the right hole.**

12. **Solder the battery connector in place as pictured.** You can use the provided holes to pull the wires through – this will act as a strain relief for the connection.

  ![](https://raw.githubusercontent.com/LOM-instruments/Elektrosluch-Mini/master/photo/tutorial/postup_0010.jpg)