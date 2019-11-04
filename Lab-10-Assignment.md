## Objective:
 To Deploy an application in Heroku.

## Prerequisites:
1. ExpressJs
2. Angular
3. WebStorm IDE
4. Node
5. Heroku CLI

## Design / Implementation:
1. Created Heroku account (https://signup.heroku.com/account).
![](https://github.com/ManideepNadimpelli/ASE_Lab10/blob/master/Screenshots/1.PNG)

2. Logged in to Heroku using Heroku login command.
![](https://github.com/ManideepNadimpelli/ASE_Lab10/blob/master/Screenshots/2.1.PNG)

![](https://github.com/ManideepNadimpelli/ASE_Lab10/blob/master/Screenshots/2.2.PNG)

![](https://github.com/ManideepNadimpelli/ASE_Lab10/blob/master/Screenshots/2.3.PNG)

3. Added npm and node versions in pacakage.json. Created Procfile 
![](https://github.com/ManideepNadimpelli/ASE_Lab10/blob/master/Screenshots/3.1.PNG)

![](https://github.com/ManideepNadimpelli/ASE_Lab10/blob/master/Screenshots/3.2.PNG)

4. In index.js file Added process.env.PORT || 3000 .
![](https://github.com/ManideepNadimpelli/ASE_Lab10/blob/master/Screenshots/4.PNG)

5. Pushed the code to Heroku before that performed got commit. Using
* git add.
* git commit -am "Lab10"
* git push heroku master
![](https://github.com/ManideepNadimpelli/ASE_Lab10/blob/master/Screenshots/5.1.PNG)

![](https://github.com/ManideepNadimpelli/ASE_Lab10/blob/master/Screenshots/5.2.PNG)

6. Deployed the application to Heroku successfully. The URL of my application is [https://manideep-ase-lab10.herokuapp.com/](https://manideep-ase-lab10.herokuapp.com/).

## Sample Output:
1. Login page.
![](https://github.com/ManideepNadimpelli/ASE_Lab10/blob/master/Screenshots/6.PNG)

2. Sign up page.
![](https://github.com/ManideepNadimpelli/ASE_Lab10/blob/master/Screenshots/7.PNG)

3. After successful sign in user data be displayed.
![](https://github.com/ManideepNadimpelli/ASE_Lab10/blob/master/Screenshots/8.PNG)
![](https://github.com/ManideepNadimpelli/ASE_Lab10/blob/master/Screenshots/9.PNG)

## Conclusion:
Understood the deployment process using Heroku.