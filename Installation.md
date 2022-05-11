This project was created on a Windows 64-bit OS using VS Code and Node.js. Download the latest version of [VS Code](https://code.visualstudio.com/download) and [Node.js](https://nodejs.org/en/download/). 


Detailed instruction on how host and create a back-end for this project on AWS can be found [here](https://github.com/CSE3311-Team8/SampleSLProject/wiki/How-To-Host-on-Amazon-Web-Services-(AWS)). Complete this installation guide first then complete the hosting instructions.



To clone  this project, head to the [SampleSLProject](https://github.com/CSE3311-Team8/SampleSLProject) repository and expand Code drop-down.
![image](https://user-images.githubusercontent.com/80980080/167752364-1fa14d77-1685-417f-a31a-c516ac8e2ef9.png)

Choose your preferred method for cloning. For detailed instruction on how to clone a project from a GitHub repository, see their documentation [here](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository).

In these instructions we will use VS Code. Open VS Code and head to the version control tab. Copy the project's url and paste in the 'Clone from URL' input field. Click on 'Clone Repository'.

![image](https://user-images.githubusercontent.com/80980080/167756783-0e780683-4e6d-42e6-95d9-d2f633448170.png)


Next, choose where you want to save the project in your local machine.
![image](https://user-images.githubusercontent.com/80980080/167757300-33aa1294-41c3-4eae-8094-1ba975703bf8.png)

On bottom right-side of scree, click 'Open' to open the cloned folder in VS Code.
![image](https://user-images.githubusercontent.com/80980080/167757662-8798e731-f825-4546-9301-4a684a9b8e07.png)

The files for this project should now be available for editing.

![image](https://user-images.githubusercontent.com/80980080/167758135-e0bb79ef-b04e-48d2-b6fe-933786b98a27.png)

Click on the file 'package.json'. This file contains the dependencies necessary for this project to execute properly. To install these dependencies, open a new terminal in VS Code. Make sure you are in the root directory for the project.

In the terminal, type 'npm install' and press enter.
![image](https://user-images.githubusercontent.com/80980080/167758683-59c7d4f2-d81d-46fa-ad9a-a163d71923c6.png)

Once dependencies are done installing, a subdirectory named 'node_modules' will be created in root directory for project.
![image](https://user-images.githubusercontent.com/80980080/167759138-8b0584b7-1456-4491-88ce-62b2f0ee20c8.png)


Note that the following two lines, 'import awsExports from './aws-exports';' and 'Amplify.configure(awsExports);', will be commented out in both **app.js** and **index.js** files. This is so that the project launches in the browser without issues when there is no back-end for the project. When a back-end is created using the [hosting instructions](https://github.com/CSE3311-Team8/SampleSLProject/wiki/How-To-Host-on-Amazon-Web-Services-(AWS)) in this wiki, a file 'aws_exports.js' is auto generated and you will be instructed on when to uncomment these lines on code.

![image](https://user-images.githubusercontent.com/80980080/167770613-9f6f4fc8-db61-458c-b249-b1d472c34f42.png)


To launch project in the localhost for you browser, type 'npm start' in the terminal and press enter. 
![image](https://user-images.githubusercontent.com/80980080/167759425-cbdb4d27-0a90-4d39-991f-5a412ebff809.png)
![image](https://user-images.githubusercontent.com/80980080/167759765-1cffe500-270b-427b-af3d-3cb42bd6233d.png)


The app should open in a new browser window. If app does not automatically open in browser, open a new browser window and go to http://localhost:3000/ 

![image](https://user-images.githubusercontent.com/80980080/167759863-8c9439b6-a192-4057-971a-42096555c84d.png)

You have successfully cloned this project!




