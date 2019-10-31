# Using the Lesson Generator
The Lesson Generator app located at `/srv/shiny-server/Lesson-Generator/` is used to develop a personalized learning plan for the user. This plan is encoded into a URL for ease of sharing. 

## Curricula 
Curricula provide content on the personalized lesson plan screen. These can be stand alone information such as how to install AdventR or how to join the R User Group. Alternatively, they can provide context for the modules presented afterwards. 

## Modules
Modules are the main items to be learned in consumable units. The core lessons have LearnR support for interactive coding and question and answer. Alternatively, modules can be links to content hosted elsewhere. 

## The Lesson Generator has 3 Main Parts
1. An input box for the user's name
2. A text box to input a short message. Note that line breaks and rich text are not supported. 
3. Smart text boxes for selecting curricula and modules

## Selecting Curricula and Modules
* The selection area has two boxes, one for curricula and one for modules
* The first selection should always be a curriculum: either the Blank Curriculum for no content (100) or a specific curriculum. 
  * For ease of selection, you may click the `Use Default Modules in Curricula` check box. This will automatically include all of the suggested modules for that curriculum below it. 
* After selecting a curriculum, you select any modules which should be presented with the curriculum.
* Additional curricula and their accompanying modules can be added subsequently

<a><img src="https://i.imgur.com/bGmK0nS.png" height="50%" width="75%" ></a>

## Relationship between Lesson Generator Settings and the Ultimate Personalized Learning Plan
This graphic annotates the relationship between Lesson Generator settings and the learning plan presented to the user. 

![Relationship of Lesson Generator to Learning Plan](https://i.imgur.com/lRhSWu1.png)
