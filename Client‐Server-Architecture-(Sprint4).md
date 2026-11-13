# Change Log
We initially intended for this application to be entirely used on a single client, but as per our instructors' requirements for this sprint, we had to change to a client-server architecture as we studied in the course. This complicated the task of implementing this application,

# Technology Used
For the client, we used React as the foundation for our application. To simulate the browser environment in which the application will be deployed, we used Vite.

For the server, we used typescript to keep our types clean on the server-side application too. We integrated ExifTool into our application using the nodejs wrapper "exiftool-vendored". We could have chosen to integrate a system-wide ExifTool, but it required extra effort to re-implement the JSON readers and types integration already done in the wrapper, so it was more reasonable to use the wrapper instead. We then used Express and CORS as a way to more easily implement the server within our restricted time frame. Express allows for easier routing, JSON and data stream parsing, and easier server interaction with the client UI. CORS was used as a way to allow for local development of the client-server interactions through modern high-security browsers. 

For the database, we went with the NoSQL MongoDB due to its relative ease to set up with Node.js/Express components compared to other options like firebase or the SQL databases due to higher complexity/excess features for our application (handling documents of metadata tags). MongoDB used alongside mongoose and multer dependencies really helped to make processing files into and out of the database much easier.

# Contributions and Design Decisions
This project was incrementally developed with a lot of time and energy put into eliciting requirements from instructors (for design requirements), the internet and peers (for general openly available alternatives and best practices), and our project members (for engineering practicality). In terms of team contribution, due to the tight time period and inconsistent schedule of group members, the workload was fairly unbalanced. Most of the group was not able to contribute substantially during Sprint 4 due to the requirement changing to Client-Server so rapidly, with Justin being the only one left doing nearly the entirety of the design, implementation, and verification while everyone else could only make minor contributions based off Justin's work much later into the sprint. Though in retrospect, Sprint 2 or 3, the UI layer which Justin worked off of for Sprint 4, was fortunately quite substantial and heavily contributed by Timmy (wiki and design work) and Evan (who made the scaffold for the project), with Yusuf and Adithya making appreciable contributions. Justin and Timmy made the majority of the contributions in this wiki to guide future development, while Evan and Yusuf substantially communicated their design ideas through words. Yusuf and Adithya usually make minor contributions when available, though their schedules often restrict them from substantially contributing, with Adithya missing sprint 3 entirely. Even if the majority of the group barely contributed to this Sprint 4, everyone has contributed at least some way in the past that has built up to this bigger solution. However, in terms of this sprint 4, Justin has contributed 95% of the work for everything, implementing every functionality in feature 1 (albeit unrefined), while Evan and Adithya contributed the other 5% in small changes to Warnings.tsx and Navigation.tsx. It was truly unfortunate that we had so little time to truly understand our requirements for the client-server model design.

For this sprint, we decided to implement a Client <--> Server <--> Persistence architecture to align with the design concepts discussed in the course. The Client layer consists of React UI components (App.tsx, Navigation.tsx, Dropzone.tsx, etc.) and functions (useImageCount.ts, Router.tsx). The Server layer implemented the core logic of the program through multer memory handling and exiftool metadata parsing. The Persistence layer was implemented via MongoDB schemas, mongoose models, and database query and storage.

### Conceptual Class Diagram (Static Design: Problem Modeling)
<img width="900" height="612" alt="image" src="https://github.com/user-attachments/assets/b68ced75-4fff-41b7-96c9-1ab214873388" />

The conceptual class diagram was directly derived from our project use case diagram and understanding of metadata tags. Actors identified in the system requirements (Journalist, Content Creator, and Tourist) serve as the primary external entities that initiate use cases like viewing metadata and privacy warnings. These actors interact with the core domain entities (ImageRecord, Metadata, and Location), which together captures the dynamic environment in which our program must serve.

### Detailed Class Diagram (Static Design: Solution Modeling)
<img width="900" height="1622" alt="image" src="https://github.com/user-attachments/assets/a51d184b-7fa2-4f3e-92b7-4d9c84791944" />

The detailed class diagram provides a solution-level blueprint of Project Calypso, connecting our system design with the development-focused architecture built through vite + react (client) + express (server) + mongodb (database). It highlights the core ideas of the system using UML-based diagrams that showcase the properties and functionalities of each module within the program, specifically with regard to how they serve their architectural layer purpose: client, server, or persistence.

### Sequence Diagram (Dynamic Design): Image Upload & Processing
<img width="900" height="505" alt="image" src="https://github.com/user-attachments/assets/a4205dbd-1580-4480-97da-b9f22c354ae1" />

### Sequence Diagram (Dynamic Design): Image List Display & Filtering 
<img width="900" height="412" alt="image" src="https://github.com/user-attachments/assets/72fe2843-578d-4cbc-9e20-35d3cf8479a1" />


# Software Reuse
The code from the template React Typescript webpage was used as a base template for the home page. It was useful because we were all beginners and it laid the foundation for how we use HTML and JavaScript elements within Typescript to build the client and then refine up to the Client-Server architecture.