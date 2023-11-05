# Setting up the Proposed Worklog
One of the key improvements is the setting of a proposed worklog before adding it. For each entry in the proposed worklog, a new item "Add custom worklog" has been added to the worklog menu.

![image](https://github.com/tolmachev-pravo/pet-jira-workflow/assets/62241382/d1e7a54d-d451-4d44-a720-0d332cd6b6da)

By simply clicking on it  opens a familiar window preconfigured with the current settings of the corresponding entry. This allows for seamless customization of parameters such as worklog time and comments.

![image](https://github.com/tolmachev-pravo/pet-jira-workflow/assets/62241382/1f940fa9-45d1-42d6-8735-f1fdcd82d00a)

# User Interface Enhancements
To maintain consistency with our system's standard button appearance, we have revamped the buttons/icons located to the right of each worklog entry. Previously, these buttons had a rounded shape that deviated slightly from our desired standard. Now, they have been redesigned to have a rectangular shape, aligning with the overall button design of our system. Additionally, we have differentiated between buttons and icons to improve visual clarity. The "Add" button retains its button format, while the checkmark for added entries is now represented as an icon.

![image](https://github.com/tolmachev-pravo/pet-jira-workflow/assets/62241382/306d4e24-9f6a-4dbf-b113-03387d4657c1)


# Enhanced Worklog Binding Logic
In our pursuit of providing a more flexible worklog management experience, we have reevaluated the logic behind worklog binding. Previously, the strict link between the actual start time and proposed end time caused limitations. We have now implemented a new approach that calculates the binding based on the maximum match of the execution time range. This allows for greater adaptability, enabling users to combine worklogs added through various sources, such as the Jira interface, effortlessly.