# EEI-DSS User Interface Documentation

This is the documentation page of the **EEI-DSS** user interface. An analytical description of all the available functionalities is provided, along with representative screenshots of the actual implementation.

The **EEI-DSS** runs by default on port 3000. However, this can be modified by the user.

This interface allows users to generate a **Virtual Energy Performance Certificate (EPC)** for their buildings, offering details about the **Energy Class** and **Total Energy Consumption**, as well as insightful graphical representations, showcasing the **Mean Energy Consumption** (2017-2020) and key factors contributing to **Heat Losses** in the specific building. Next, users are presented with an extensive catalog of Energy Efficiency Measures. The platform then performs calculations and presents an updated EPC that would be issued if these measures were implemented within the building. Admin users have the permission to edit the base cost of the Energy Efficiency Measures, allowing the platform to be constantly up-to-date based on the market prices.

A more detailed description follows.

## User Interface (UI) Functionalities

### Sign-In page

This front-end application is fully integrated with **I-NERGY's Security Framework**, which is based on **Keycloak**, an open-source identity and access management solution. Thus, upon trying to access the platform without being logged-in, it automatically navigates the users to the common sign-in page (as illustrated below) created for the needs of the project.

![Sign-In Page](https://github.com/I-NERGY/EEI_Service_frontend/assets/42711392/ac512374-99a2-4190-9869-17984c5ea86b)

### Homepage

The Homepage displays the main capabilities of the dashboard in headtitles, as illustrated below:

![Homepage](https://github.com/I-NERGY/EEI_Service_frontend/assets/42711392/7e179ee6-5a54-4c07-9014-5f51a5d20f2a)

### User Profile

In this page all the information about the user is enlisted. This information derive from the platform's integration with the project's Security Framework and contain the **username**, the **user roles**, and the **name** of the user.

![User Profile](https://github.com/I-NERGY/EEI_Service_frontend/assets/42711392/799f5504-5f68-4b4c-a073-fe6f50625de4)

### Plan Investment page

This page is the page where the basic user flow in this dashboard begins. The end-user (**Riga citizen**) needs to choose between the available addresses, which are presented in a drop-down menu, as well as choose a resembling image of the selected building, between a set of indicative pictures. Both the addresses and the indicative images are loaded from the backend side of the application since the related data provided have been analyzed and integrated into the database. After choosing the address, a map appears at the bottom of the page, depicting the exact location of the chosen building, as well as a non-editable text field which displays the building’s total area. In the field “Building Materials”, the user must choose if the building was made with heavy or light materials, a feature essential for the calculations in the following stages of the application. With this info filled in, the user can proceed to the next page, by pressing the **“VIRTUAL EPC”** button.

![Plan Investment Page](https://github.com/I-NERGY/EEI_Service_frontend/assets/42711392/5b5bd8a4-0e6e-4a96-97fe-80e935c31bc6)

### Virtual EPC & Innovation Measures page

In this page, two main sections exist. The first one displays the calculated **Virtual EPC** data (energy class and total energy consumption) for the building of the end-user. The Energy Class is presented as a visualization next to the total energy consumption of the building in MWh/year. Additionally, two plots are depicted on this page showing further information about the predicted energy audit. The left one compares the buildings energy consumption to other ones, that were connected to the district heating database and the right plot shows the percentage of each envelope component’s heat losses to the total energy consumption of the building.

In the second section, several energy efficiency investment measures are presented, along with the calculated cost for each one of them. The user can choose as many of them as they want, and the **“Total Cost”** indicator is dynamically altered to show the sum of the related costs. By pressing the **“CALCULATE”** button, a pop-up window appears:

In this window, the users can visualize the calculated **Energy Class** and **Total Energy Consumption** of their building, in case they proceed with the energy measures investments they selected. By clicking **“YES, TRY OTHER MEASURES”** the pop-up disappears, and the users can repeat the above-described procedure. By clicking **“NO, BACK TO SERVICE PAGE”** they are redirected to the initial [**"Plan Investment page"**](#plan-investment-page).

![Virtual EPC & Innovation Measures Page](https://github.com/I-NERGY/EEI_Service_frontend/assets/42711392/f4c28a8b-f979-4953-adce-9558838abd1b)

### Admin page

The admin page is available only to users with admin privileges. All the energy efficiency measures are shown, and anyone who has access to this page can **ADD**, **DELETE** or **UPDATE** any existing measure, as illustrated below.

![Admin Page](https://github.com/I-NERGY/EEI_Service_frontend/assets/42711392/6e50138d-ef69-43f3-b72a-6837b3889939)

### Energy Measures Addition page

This page is also accessible by users with admin privileges and the users can navigate to it through the **“Admin page”**. Here, the admins can add new energy efficiency measures by filling a form that contains the following fields: **“Code”**, **“Unit”**, **“Lambda (λ)”**, **“Total cost”** and **“Description”**. All the mentioned fields are required. Upon successful submission, a notification appears in the bottom left of the screen, letting the user know that the measure has been saved and the newly added measure is available for editing in the [**"Admin Page"**](#admin-page).

![Energy Measures Addition Page](https://github.com/I-NERGY/EEI_Service_frontend/assets/42711392/6edbbdde-865c-4c46-9ed3-f2a4dd63f789)

## Additional Features

### Security Framework integration

As mentioned above, this front-end application is fully integrated with **I-NERGY's Security Framework**, which is based on **Keycloak**, an open-source identity and access management solution. This integration allows denying access to the dashboard for non-logged-in users. Additionally, it allows allowing access to specific pages (in our case the [**"Admin Page"**](#admin-page) and the [**"Energy Measures Addition Page"**](#energy-measures-addition-page)), only to users with specific roles, ensuring, thus, the integrity of the application and the data is handled.

### Bilingual support

This front-end application is properly configured to support two languages: **English** and **Latvian**. On the header of the application, there is a dropdown menu that allows the user to change the language of the whole page. The application, then, "remembers" the user's choice and retains this language until it is changed again. In the following figure, a comparison of the [**"Virtual EPC & Innovation Measures page"**](#virtual-epc--innovation-measures-page), in **English** and **Latvian**, is displayed:

![Bilingual Support](https://github.com/I-NERGY/EEI_Service_frontend/assets/42711392/65ccbba3-b169-4a05-a737-560c177fbbe1)

## Deployment Instructions

For instructions regarding the deployment of the **EEI DSS** UI, please refer to the [README.md](https://github.com/I-NERGY/EEI_Service_frontend) file.
