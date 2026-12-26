# This will be the a log of my reading of Nand2tetris book and projects made in Sebastian Lague Digital Logic sim will be referenced as DLS

## 23-10-2026
- ### At page 10
In the previous days independently of the book and by watching Sebastian Lague videos i made a one bit and 4-bit and 8-bit 
adder 
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
Those were made by taking each question in the video as a question to solve not following the video to make the chips

## 24-10-2026
- ### At page 12
Couldn't read a lot today because I had to study two lecture in electrical materials 

## 25-10-2026
- ### At page 19
Stopped when they started talking into boolean algebra because right now my brain is fried, and need to recheck on how nand gates to made and work in real life to link computers and real life implementation together

## 28-10-2026 
- ### At page 21
- ### Appendix 1 at 290
### To be done
1. Need to touch upon what is a boolean function and what is a boolean expression, hopefully after Appendix 1 I will understand better
2. Memorize a little bit the boolean functions at Figure 1.2

## 12-11-2026
- ### At page 21
- ### Appendix 1 Done to A1.2
Been a cumbersome 2 weeks of midterms, but logical circuits design had sop and pos in it, so if fast forwarded appendix 1 part 2 without too much complication

## 13-11-2026
- ### At page 23
- ### Appendix 1 Done to A1.2
Wanted to implement Xor first to continue reading but on a trip, so I couldn't get on a computer 

## 14-11-2026
- ### At page 24
- ### Appendix 1 Done to A1.2
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a511a66c-3e19-4024-85ab-273b4b4fb777" />
Just played around with DLS and re implemented basic Logic gates NOT, AND, OR and XOR

## 16-11-2026
- ### At page 27
- ### Appendix 1 Done to A1.2
![alt text](image-3.png)
![alt text](image-4.png)
![alt text](image-5.png)
Understood Xor gate wrong last time, so I reimplemented it and tried writing .hdl, .tst and using first application of the software suite

## 17-11-2026
- ### At page 37
- ### Appendix 1 Done to A1.2
### To be done
1. Most of project 1 in hdl and in DLS 

## 19-11-2026
- ### At page 37
- ### Appendix 1 Done to A1.2

Did some logic gate from project 1

#### Mux
![alt text](image-6.png)
-
#### DMux
![alt text](image-7.png)
-
#### Not16
![alt text](image-8.png)
-
#### And8 and And16
![alt text](image-9.png)
![alt text](image-10.png)
-
#### Or4, Or8 and Or16
![alt text](image-11.png)
![alt text](image-12.png)
![alt text](image-13.png)
-
#### Mux16
![alt text](image-14.png)
-
https://github.com/user-attachments/assets/f5baf467-17be-48c6-a8ed-ba4b32744c2b

## 20-11-2026
- ### At page 37
- ### Appendix 1 Done to A1.2

Went to DLS community edit so back ported all my older gates to use 16 Buses and implemented MUX4WAY16 and MUX8WAY16

#### Not16 
![alt text](image-16.png)
-
#### And16
![alt text](image-15.png)
-
#### Or16
![alt text](image-17.png)
-
#### Or8Way
![alt text](image-18.png)
-
#### Mux4Way16
![alt text](image-19.png)
-
#### Mux8Way16
![alt text](image-20.png)

## 21-11-2026
- ### At page 37
- ### Appendix 1 Done to A1.2
- ### Appendix 2 Done to A2.2
#### Chapter 1 ✅
Finally finished Chapter 1 and Project 1 🥳

#### DMux4Way
![alt text](image-21.png)
-
#### DMux8Way
![alt text](image-22.png)
-
And with this DLS for Chapter 1 is Done onto HDL
### HDL
Don't Should I add their implementation or not they are already stored in the repo in ./Project 1/HDL/* (Really have no idea what I wrote here it was probably late at night)

Something worth mentioning is Fanner8Bus and Fanner16Bus
![![alt text](image-24.png)](image-23.png)
To Add capability like this I made Fanners
#### Fanner8Bus
![alt text](image-25.png)
-
#### Fanner16Bus
![alt text](image-26.png)
-

## 23-11-2026
- ### At page 46
- ### Appendix 1 Done to A1.2
- ### Appendix 2 Done to A2.2

#### HalfAdder
![alt text](image-27.png)
-
#### FullAdder
![alt text](image-28.png)
-
#### Add4
![alt text](image-29.png)
-
#### Add8
![alt text](image-30.png)
-
#### Add16
![alt text](image-31.png)
-

## 18-12-2026
- ### At page 46
- ### Appendix 1 Done to A1.2
- ### Appendix 2 Done to A2.2

#### INC2
![alt text](image-32.png)
-
#### INC4
![alt text](image-33.png)
-
Still can't figure out still how to implement the Inc16 

## 19-12-2026
- ### At page 46
- ### Appendix 1 Done to A1.2
- ### Appendix 2 Done to A2.2

#### INC2
![alt text](image-35.png)
-
#### INC4
![alt text](image-34.png)
-
#### INC8
![alt text](image-36.png)
-
#### INC16
![alt text](image-37.png)
-
https://github.com/user-attachments/assets/61f3a2e4-4e7d-42bf-b9b9-af36f7add49b

This was the hardest gate till now to make took over an hour and a half and that is this day only not the day before it, but I think I'm satisfied with the implementation as if follows other gates in the same way where two 2X gate can make 4X gate and so forth and first time using boolean algebra from logic circuits design course so it wasn't a waste of time
## 21-12-2026
Don't know why but starting working on the ALU late at night and I don't the current state is good and will be re-implemented 
#### SEMI-ALU
![alt text](image-38.png)
-
## 21-12-2026
#### HACK
![alt text](image-39.png)
-
I have exams so could't finish it today
## 24-12-2026
#### HACK
![alt text](image-40.png)
The math exam destroyed my academic future so I finished the ALU

## 25-12-2026
# Chapter 2 is now done, finally onto memory🔥🔥🔥🔥🔥
- ### At page 53
- ### Appendix 1 Done to A1.2
- ### Appendix 2 Done to A2.2
#### Inc2
![alt text](image-43.png)
-
Re-did it, always thought it was bad but now it's better
#### Hack 
![alt text](image-41.png)
-
#### Hack-Simple
![alt text](image-42.png)
-
They are the same but one is more artistic and all of them are now implemented in hdl

