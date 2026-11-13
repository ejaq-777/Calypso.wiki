# Change Log
We initially intended for this application to be entirely used on a single client, but as per our instructors' requirements for this sprint, we had to change to a client-server architecture as we studied in the course. This complicated the task of implementing this application,

# Technology Used
For the client, we used React as the foundation for our application. To simulate the browser environment in which the application will be deployed, we used Vite.

For the server, we used typescript to keep our types clean on the server-side application too. We integrated ExifTool into our application using the nodejs wrapper "exiftool-vendored". We could have chosen to integrate a system-wide ExifTool, but it required extra effort to re-implement the JSON readers and types integration already done in the wrapper, so it was more reasonable to use the wrapper instead. We then used Express and CORS as a way to more easily implement the server within our restricted time frame. Express allows for easier routing, JSON and data stream parsing, and easier server interaction with the client UI. CORS was used as a way to allow for local development of the client-server interactions through modern high-security browsers. 

For the database, we went with the NoSQL MongoDB due to its relative ease to set up with Node.js/Express components compared to other options like firebase or the SQL databases due to higher complexity/excess features for our application (handling documents of metadata tags). MongoDB used alongside mongoose and multer dependencies really helped to make processing files into and out of the database much easier.

# Contributions and Design Decisions
This project was incrementally developed with a lot of time and energy put into eliciting requirements from instructors (for design requirements), the internet and peers (for general openly available alternatives and best practices), and our project members (for engineering practicality). 

### Conceptual Class Diagram (Static Design)
<img width="501" height="600" alt="image" src="https://github.com/user-attachments/assets/024bf23a-83fb-49d5-b2a1-6f00f12852fd" />

### Detailed Class Diagram (Static Design)
<img width="793" height="678" alt="Screenshot 2026-11-13 082158" src="https://github.com/user-attachments/assets/772ba319-1153-4347-9edb-96c55cfe0e73" />
          <img width="596" height="756" alt="Screenshot 2026-11-13 082220" src="https://github.com/user-attachments/assets/6a113051-09ba-4d8e-b229-be8fdfef4d05" />


# Software Reuse
The code from the template React Typescript webpage was used as a base template for the home page. It was useful because we were all beginners and it laid the foundation for how we use HTML and JavaScript elements within Typescript to build the client and then refine up to the Client-Server architecture.