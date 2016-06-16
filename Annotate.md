# Annotate

[Github link](https://github.com/ctran/annotate_models)

**Description** 
***
Annotate is a ruby gem that adds comments summarizing the current schema to the top or bottom of the corresponding ActiveRecord models and specs files

**Purpose**
***
Schemas are potentially hard to remember, especially the bigger the project is. This gem gives the information we need directly on the models and specs files without the need to open schema.rb and look for the relevant table. Basically, making our life as rails developer easier 😄 

**Process**
***
Every time the project's schema is updated (i.e., a new migration file is added and run), type the command 'annotate' on the terminal to update the schema comments