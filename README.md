This repository holds my portfolio work from CS-340 at Southern New Hampshire University. The project is a web dashboard that helps Grazioso Salvare, an international rescue-animal training company, 
find shelter dogs that are good candidates for search-and-rescue training. It reads the Austin Animal Center Outcomes data from MongoDB and lets staff filter, browse, chart, 
and map the dogs without writing any database queries themselves.

Repository contents
ProjectTwoDashboard.ipynb: the final Dash dashboard, built in a Jupyter Notebook
animal_shelter.py: the AnimalShelter CRUD Python module from Project One
CS340Project_2_Readme.docx: the full project README, with screenshots, tools, setup steps, and challenges
Reflection

How do you write programs that are maintainable, readable, and adaptable?

I try to give each piece of code one job and keep it in one place. The AnimalShelter CRUD module from Project One is the clearest example. It wraps the PyMongo connection and the create, read, update, 
and delete operations in a single class, so the dashboard never talks to the database directly. In Project Two the dashboard only calls read() with a query dictionary and gets back a list. 
That separation paid off quickly. When the _id field crashed the data table, I fixed it once in a shared fetch_dataframe() function instead of in every callback, and building the rescue filters became a matter 
of writing query dictionaries in a build_query() function rather than touching connection code. I also replaced the starter code's column-number lookups on the map with column names, so the map would not break 
if the column order changed. Readable names, small functions, and comments that explain why something is done make the code easier for me to come back to and easier for someone else to pick up.

Because the CRUD module knows nothing about dashboards, it can be reused anywhere Python needs to work with this data. It could back a REST API, a scheduled reporting script, a data-cleanup tool, 
or a different front end for another organization that uses the same shelter data. With small changes to the connection settings it could point at a different database or collection entirely.

How do you approach a problem as a computer scientist?

I start by pinning down exactly what the client needs before writing code. For Grazioso Salvare, that meant working from the Dashboard Specifications Document and its Rescue Type and Preferred Dog Breeds table, 
and turning each rescue type into concrete criteria: a breed list, a required sex, and a training age range in weeks. From there I broke the work into small pieces that I could build and test one at a time. 
I got an unfiltered table working first, then added the filters, then the pie chart and map, and finally the branding. I tested each filter and the Reset option before moving on, 
and handled edge cases like an empty result or a stale row selection so the dashboard shows a message instead of an error.

This project differed from earlier courses because it was organized around a real client's requirements and a full stack, from the database through to the interface, 
rather than a single program or exercise. I had to think about how the Model-View-Controller pieces fit together and push the filtering into MongoDB queries instead of doing it in Python.
For future client requests, I would start the same way: gather the requirements in writing, design the data model and queries around the questions the client actually needs answered, 
use a database account with only the permissions it needs, keep database access in a reusable module, and build and test in small steps with real data.

What do computer scientists do, and why does it matter?

Computer scientists take problems that people are solving slowly or by hand and build systems that solve them reliably and at scale. 
That matters because good software gives people time and better information to make decisions. Without a tool like this dashboard, Grazioso Salvare staff would have to search through thousands of shelter records 
or write database queries themselves to find suitable dogs. With it, they can pick a rescue type, see only the dogs that match their training criteria, 
check the breed mix at a glance, and locate a specific animal on a map. That saves time, reduces mistakes, and helps them find more candidates for rescue training, which supports both the company's mission and the 
animals who might otherwise be overlooked.
