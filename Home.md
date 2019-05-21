Welcome to the Penguins_AIforEarth wiki!

Here are some notes to help guide our project.

# Metrics of model success

One of the key decisions for the project is how we measure the success of the model. We've identified two metrics of success: (1) how well does the model do when asked to identify the presence of guano (i.e. a 0/1 measure indicating "this image crop contains guano or does not contain guano"), and (2) can the model accurately segment and classify guano in scenes containing guano. For metric #1, we could use something like recall and precision; for metric #2, we could use Union over Intersection (which requires expert annotated test scenes) or a qualitative scale of segmentation accuracy based on expert judgement.