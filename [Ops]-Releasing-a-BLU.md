## What

This doc will cover how to release a BLU once the instructor version of the repo is created. For this document, let's use the example of BLU07.

## The instructors say it's ready to go

After instructors have finished creating the learning content and then followed this [wiki page](https://github.com/LDSSA/wiki/wiki/Using-nbgrader-for-Exercise-Notebooks) they will have a version of the `BLU07-instructors` repository that is ready to go out to the students!

Once they drop into the #dev-ops channel and ask for it to be released, do one last check to make sure that the learning notebooks and the instructor version of the exercise notebook are present. Of particular importance is the exercise notebook which should look like this:

<img src="https://i.imgur.com/EJ95K64.png">

## Make it real on jupyter hub

Our running instance of [jupyter hub](https://hub.lisbondatascience.org/services/ldssa) is where the exercise notebook is stored so that the portal can access it.

Take from the instructors version of the repo only the necessary files and folders - this means the exercise notebook itself and the data files that are necessary for the exercises. It is very important that you don't include anything else as this is very hard on nbgrader.

TODO: Confirm with Hugo Castilho that you need ssh access with sudo and you do everything by scp.

Once it is uploaded you will get a new entry in jupyter hub and you will need to generate the student version of the notebook which you can do by hitting the "generate" student hat button next to your BLU.

<img src="https://i.imgur.com/9UPKxfB.png" width="400px">

The generated version will show up in the [`release` directory](https://hub.lisbondatascience.org/services/ldssa/tree/release/) which is [here](https://hub.lisbondatascience.org/services/ldssa/tree/release/BLU07) for BLU07. Select it and hit the download button and you've got the student version of the notebook!

<img width="500px" src="https://i.imgur.com/0MNs9hI.png">

This is the notebook that you'll include in the final delivery to the students so keep this around.

## Add it to the portal

Now that it's in jupyter hub, we need to make the student portal aware of it's existence. 

### Create your learning unit

Go [here](https://portal.lisbondatascience.org/admin/learning-units) and click the "add new button" and fill in the form. For BLU07, the fields look like the following

- name: Feature Extraction
- short code: BLU07
- description: Copied a few paragraphs from the README
- main instructor: pedro ferreira

Save and you should get an entry in the learning units that looks like this

<img src="https://i.imgur.com/3BXlYYf.png">

### Create the learning event

If this is the first BLU for your specialization, you'll need to create a learning event that will be used for the rest of your specialization. Navigate [here](https://portal.lisbondatascience.org/admin/learning-events) and select "add new" to be taken to a form that for BLU07 that is part of the 4th specialization:

- name: Specialization #4
- description: NLP
- start time: 2018-06-29 09:00:00
- place: TBA
    - this field is not useful here but it is required
- google maps url: http
    - this field is not useful here but it is required
- batch: 2

Then when it's all done, you should get an entry that looks like this

<img src="https://i.imgur.com/S5IxT3m.png">

### Create the learning event unit

Navigate [here](https://portal.lisbondatascience.org/admin/learning-event-units/create) to create your learning event unit. The most important part of this is getting the nbgrader id from this [table here](https://portal.lisbondatascience.org/admin/learning-units-nbgrader). For BLU07 the form fields will look like this:

- nbgrader assignment id: 915242688bd1460ebf50379717709818
- start time: 9:00
  - this field is required so just fill something in
- end time: 12:00
  - this field is not required so just fill something in
- Learning event: Specialization #4
- Learning units: Feature Extraction

After you complete it, you should get an entry that looks like this:

<img src="https://i.imgur.com/QCk9Bqa.png">

### Make sure it works

Now everything should be in place! Log in using our test user (ask for the username / pass on the #dev-ops channel) and do a test submission.

This part is very manual and if everything goes well will take you about 10 or 15 minutes to just copy-paste the answers from the instructor version and

1. Make sure that it runs on your own local machine without failing any asserts
1. Make sure that you can upload it and get a 100% score

## Now let's tie it all together

Now it's time to create the final version of the repo and release it!

1. Create a new private repo that has the same name but without the `-instructors` at the end of it
1. Manually copy the contents of the instructors repo into the students repo
1. Replace the instructor version of the exercise notebook with the one you downloaded
    - DON'T replace it with the one you used to test - don't want to give away the answers!
1. Add an MIT license to it
1. Make the repo public
1. Ask the main instructor to announce it to the students!