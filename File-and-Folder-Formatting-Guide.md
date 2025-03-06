Since Obsidian works with standard Markdown files, there is some amount of file management that is necessary to manually maintain. This wiki article is intended to describe the format of files and folders that we want to maintain in this knowledgebase.


# Folder Structure
We aim to keep each file of a manageable size, this informs the way we split files and folders out. Taking the `content` folder in the root of the repository, the split should look something like this.
```
content
├── major-task-1
│   ├── track-1 (Track 1 of major task 1 has steps 1a, 1b, and 1c).
│   │   ├── media
│   │   │   ├── step-1a-img1.jpg
│   │   │   ├── step-1a-img2.jpg
│   │   │   └── step-1b-img1.png
│   │   ├── major-task-1-step-1a.md
│   │   ├── major-task-1-step-1b.md
│   │   └── major-task-1-step-1c.md
│   ├── track-2 (Track 2 of major task 1 has steps 2.1 and 2.2).
│   │   ├── media
│   │   │   └── step-2-1-screenshot.png
│   │   ├── task-step-2-1.md
│   │   └── task-step-2-2.md
│   └── track-3 (Track 3 of major task 1 has only one step, step 3).
│       ├── media
│       └── task-step-3.md
└── major-task-2
    └── ...
```
Here is the dissection of how this works:
* The first layer of folder structure is labeled "major task" here. A major task is any set of instructions that does not belong with others. For example, FRC A/V setup and FTC A/V setup could be two major tasks.
* The second layer of folder structure is labeled as "tracks" here. A track is any set of instructions within the major task that can be executed independently of another. Tracks may have dependencies on one another, but their steps can be carried out without significant reliance on steps in another track. For example, within an A/V setup context, setting up cameras and setting up the projection screen are two tracks; while the screen is useless without the cameras, the steps can each be carried out independently of one another, as the screen will not fail to have one of its legs because the cameras have not been set up yet.
* Inside each track are sets of steps or instructions. The steps are (either directly or indirectly) dependent on one another, and must be carried out in order one at a time. For example, within an A/V setup context, two steps would be plugging a camera in and turning it on. 

For a unified look and feel, the first and second layer of folder structures must be replicated as shown here, though what each is named is up to the author. Feel free to call them "phases" or another preferred term instead of tracks, if desired. Additionally, the numbering scheme can be tailored as desired, though we ask that you keep it consistent within a given major task (i.e., **don't** do what is shown above, where the steps go from 1a, 1b, and 1c to 2.1 and 2.2).