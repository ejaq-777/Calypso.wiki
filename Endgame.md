# Change log 
We had initially thought that the simple Feature 1 would be enough for this short semester project, but we quickly realized via our TA that our requirements had been updated to include new features. Specifically, these features had to enable directly modifying the data structures within the database. To enable a seamless editing experience for the user, we had to add several additional functionalities that supported these more advanced features. Specifically, these were Features 3 & 4 as listed in our Projects page (we had already implemented Features 1 & 2).
# Technology used 
Using React, we added many more client routes to the server that enabled us to extensively modify the database (which processes the data using ExifTool), which follows according to the observer design pattern where the server subscribes to calls from the client. We utilized the client-server software architecture for the backend and adhered to Krug's Navigation Conventions for the frontend.

For the server, we used typescript, ExifTool via the nodejs wrapper "exiftool-vendored", Express and CORS to implement the server simulation. Express allows for easier routing, JSON and data stream parsing, and easier server interaction with the client UI. CORS was used as a way to allow for local development of the client-server interactions through modern high-security browsers. 

For the database, we used NoSQL MongoDB set up with Node.js/Express components. MongoDB used alongside mongoose and multer dependencies really helped to make processing files into and out of the database much easier.
# Contributions and Design Decisions 
Unlike our previous sprint, this time we had more people adding a significant share of the features and contributing to the development and design of the final product. Timmy implemented the file search and sorting feature on the navigations page. Timmy also made additional refinements to the UI to increase visual cohesiveness. Evan implemented the download server logic and added buttons to each file on the navigations page. Adithya added the remove specific metadata logic/buttons to the warnings page. Justin added the metadata custom tag filter and batch deleting (ALL/Custom marked) metadata logic/buttons. Justin also relayed the final project requirements to the team. Yusuf will add the file download options to the warnings page and is working on the clear metadata for an individual file logic. Everyone contributed equally significantly to this part of the sprint. The server logic was more complicated than expected, so it took us a bit more time to get going but, in the end, we managed to pull together a viable product.
# Software Reuse 
Other than the initial code reuse from the react page template at the beginning of the assignment, and the import of project dependencies that we mentioned in Sprint 4 that improved development workflow by providing commonly used functions like parsing server communications, we did not need to add additional software reuse since the rest of the logic was purely focused on developing server and client logic. How the server (with all its library programs) should be used to execute the functions for the planned features and how the client should present this information is all logic that did not need additional external software reuse.
# Agreement minutes with the GTA 
Write down what you agreed with the GTA, including the feature (issue number) and 
changes needed to meet this sprint instructions. 
[Metadata Field Selection Controls #24](https://github.com/ejaq-777/Calypso/issues/24) and [Feature #3 - Selective Metadata Removal #19](https://github.com/ejaq-777/Calypso/issues/19) were the two main features our GTA suggested to complete to meet this final sprint. We needed two because our completion of the last one was insufficient (although we did pass the check of not hard-coding any file data, dynamically pulling all data completely through client-server requests and responses). These features were agreed upon due to their high complexity in managing and modifying database data structures through the server, after receiving a request from the client. In retrospect, we had gone above and beyond what was necessary for this sprint, adding many more features and functionalities that managed the database and allowed the user a greater level of ease and control of their metadata through the client (searches, sorting, many filters, batch delete metadata, download). We completed Search and Direct Manipulation features in this sprint, but we had also completed complementary view (which can be achieved using the warnings page and custom filters) and progressive disclosure (which the custom tag batch delete does by only highlighting bright red when you have selected a custom tag, but also which the app naturally does with the "home > navigation > warnings" page flow that lets users go deeper into the file data).
# Takeaways from UX design, software design and implementation 
These are 3 big UX design principles that refined our product.
## Krug's Navigation Conventions
The application interface is organized in a way that is familiar to users through consistent usage of left-site id, left-local navigation and breadcrumbs, top-utilities and section headers, and content that is focused in the vertically scrolling center.
<img width="846" height="600" alt="Screenshot 2026-12-03 140023" src="https://github.com/user-attachments/assets/48fa43cf-2420-447b-9781-ae22cef90105" />

## Clear visual hierarchy
Since the inclusion of a large number of utilities will eventually lead to cluttering, we designed a tabbed style subsection for the utilities that makes a reasonable compromise between usability and space.

### Before
* Low number of utilities.
<img width="800" height="552" alt="Screenshot 2026-11-30 230919" src="https://github.com/user-attachments/assets/e96de55f-69b0-4456-832b-09aae14cad03" />

### After
* High number of utilities. We utilized tabs and sub-menus that organized cohesive elements together to reduce cognitive load.
<img width="846" height="600" alt="Screenshot 2026-12-03 140023" src="https://github.com/user-attachments/assets/48fa43cf-2420-447b-9781-ae22cef90105" />

## Immediate feedback
User always receives an immediate client response to any action, even if they need to wait for the server to complete a demanding calculation request.
<img width="938" height="227" alt="Screenshot 2026-12-03 135015" src="https://github.com/user-attachments/assets/e8690098-b629-44e5-a9c4-9b690c7dda89" />

***

Our team identified several problems during design rather than implementation. Two for example are:
## Modularity organized by code cohesion
Many functions are similar and we grouped these beforehand in order to lower the burden during coding implementation.
* Broad-level navigation page utilities are further placed into sub-groups based on their level of selectivity and modification.
<img width="900" height="685" alt="image" src="https://github.com/user-attachments/assets/78bf9f40-4831-40dd-a338-b7398e0b04f6" />

## Independent modules separated by low coupling
Grouping too many things together can cause cluttering and increase the odds of introducing bugs when making changes to functionalities that should be independent and flexible. Forcing these functionalities to use the same functions/dependencies makes the code too rigid to manage, so we separated them. the navigation page utilities focus on broad-level changes while the warnings page utilities focus on the individual file.
* Warnings page specializes in individual file processing
<img width="900" height="590" alt="image" src="https://github.com/user-attachments/assets/21853fd9-6c17-4e5b-a297-cb3fdc4c076a" />
