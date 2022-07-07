# Workshop Webpages

We have designed a standardized format for workshop information and materials. The workshop webpage is designed to contain all the necessary information for participants to learn more about what the workshop will involve and to participate. The webpage is very important because it is the legacy of the workshop and is what enables us to redeliver the same workshop with minimal effort, with potentially a new set of leaders and helpers. It is also an outward facing representation of the initiative and therefore sets the standard of what we want to achieve. 

The audience of this webpage includes 
1. Individuals interested in the workshop (who may or may not register).
2. Participants who have signed up for the workshop and need to set their machine up, or want to follow the course notes.
3. Individuals who want to follow the course is their own time. 
4. Workshop leaders and helpers who are delivering the sessions.

## Creating a new workshop 

This webpage template (and the ultimate workshop webpage) are built using Jekyll. To contribute to workshop development you will need a GitHub account and to be a member of the University of Exeter RSE Group organization (UniExeterRSE). The template is available as a repository and each workshop will require it's own repository that is generated from this template. To create a new workshop you need to select the green "Use this template"

![Use template](https://github.com/UniExeterRSE/UoE-workshop-template/blob/main/fig/use.png)

This will launch a page where you can provide some of the initial details for the repository. Specifically you need to 

* You then need to check that the **_Owner_** is set to UniExeterRSE
* Provide a name for the workshop. Please using lowercase letters only and "-" instead of spaces (e.g. intro-to-r).
* Select "Public" 

You can then click the green "Create Repository" button at the bottom.

![Complete details](https://github.com/UniExeterRSE/UoE-workshop-template/blob/main/fig/details.png)



## Editing the workshop home page

The content of the workshop home page can be editted in the `index.md` file in the main repository folder. 

The sections which need to be completed include:
* **Overview** 
a short paragraph describing the concept of the workshop and who it is targeted at.
* **At the end of this workshop you will be able to:**
Provide a bullet point list of a handful Intended Learning Objective. Guidance on vocabulary for these can be found [here](https://as.exeter.ac.uk/tqae/qualityandstandards/programme-module-development/guidance/moduledescriptorguidance/9-intendedlearningoutcomes/).
* **Pre-requisite knowledge**
Detail knowledge that will be built on in this workshop. Ideally in the form of a workshop we offer or a list of skills. If this is a beginners workshop this should be None or minimal.

## Adding content

## Adding a new page

## Page types
There are three different standardized layouts available
1. home
> This is for the workshop home page and contains all the important information for the course as well as links to other pages. It serves as a resource for individuals interested in the workshop and those signed up to attend. 
2. page
> This is for workshop content, where multiple pages are linked together in a specific order to build a workshop
3. info_page
> This is for supporting information that can be linked to from the home page.

