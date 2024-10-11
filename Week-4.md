Reading 1  

Peters emphasizes the close connection between humans and nature, suggesting that human culture and experience are rooted in natural changes. In exhibition design, this connection can be reflected in the selection of exhibits and the themes of the exhibition. For example, choosing artworks related to seasonal changes or displaying the transformations in nature (such as plant growth and animal migration) can encourage the audience to reflect on their relationship with nature. Such an exhibition is not only a visual enjoyment but also a process of contemplation and insight.  
Peters suggests that the audience is not merely spectators but active participants in experiencing time.  For exhibition design, this means creating interactive elements that encourage the audience to engage in various ways.  For instance, designing interactive installations that allow visitors to touch or manipulate objects to influence the exhibition content or enabling them to select specific seasonal backgrounds to view related exhibits can enhance their sense of involvement and deepen their understanding of time and seasons.  
  
Reading 2  
I think this clock is very suitable for people with a plan to use, you can intuitively see the daily tasks or important nodes. This kind of recording clock is like writing down daily tasks and sticking them on the refrigerator to remind yourself. This clock is very practical.  

<img width="675" alt="截屏2024-10-11 上午12 12 49" src="https://github.com/user-attachments/assets/a5f60bf9-c21e-4fc1-88fa-160515a572e0">

Using flowers to represent the passage of time, the passage of time is the law of nature, and flowers bloom and fade are also in line with the law of nature. The combination of the two clocks is very clever.  

<img width="462" alt="截屏2024-10-11 上午12 20 55" src="https://github.com/user-attachments/assets/ead429c4-057b-4655-b988-55a56ea2c07b">

sketch  
1.Each map has a person and a new route added.  

![41131728612434_ pic_hd](https://github.com/user-attachments/assets/6e5c0090-48e6-41f0-bbf5-4e6f9a7f1054)  

2. Each picture adds a lightning bolt, the more lightning the brighter the background, and records the number of lightning bolts in a rainstorm.  
 
![41141728619041_ pic_hd](https://github.com/user-attachments/assets/29e4bf75-60e6-426f-9037-c3d7dd83942d)
  
3.Each petal in the image is missing one petal at a time  

![41151728619623_ pic](https://github.com/user-attachments/assets/9f790e0b-a39c-4ff8-9683-5f454d55d185)


calendar  
https://editor.p5js.org/Grace3920/full/O3C_wNooX 

<img width="400" alt="截屏2024-10-10 下午11 04 57" src="https://github.com/user-attachments/assets/2f1fde52-bb3b-4ede-8ef3-6034f2b6ebc9">

Pseudocode  
 
1.   

FUNCTION setup()
 CREATE canvas with size 100x100
END FUNCTION
FUNCTION draw()
 SET background to gray (200)
IF mouse is pressed THEN
 DRAW a circle at (50, 50) with diameter 20
 ELSE DRAW an ellipse at (50, 50) with width 20 and height 50
END FUNCTION

https://editor.p5js.org/Grace3920/full/t509M6QMJ0

2. 
INITIALIZE last AS 0

FUNCTION setup()
    CREATE canvas with size 400x400
END FUNCTION
FUNCTION draw()
  SET m TO get current time in milliseconds
IF (m - last) >= 1000 THEN 
  SET color TO get random color
  SET background color TO color
  SET last TO m 
END IF
END FUNCTION 

https://editor.p5js.org/Grace3920/full/X_Np5PmX1







