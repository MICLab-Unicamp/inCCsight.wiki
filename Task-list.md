## Task list (after 17/12)

### General
- [X] ~~Dockerize so it works in Windows (and mac)~~
- [ ] Test in iOS (Letícia)
- [ ] Evaluate with health professional (Paulo)
   - [X] Overview (16/12/2020)
   - [ ] Install and how to use (to be scheduled)
- [ ] Evaluate with Medical Physicist (Bruno)
- [ ] Evaluate with MICLabers (Gustavo, Rafa, Diedre)
- [ ] Register software [INOVA Unicamp](https://www.inova.unicamp.br/registro-de-software-2/)

#### Documentation
- [ ] 'How to install' documentation
   - [ ] How to install Docker
   - [ ] How to find and download inCCsight repo
- [ ] 'How to use' documentation
   - [ ] How to call Docker image: be aware of flags and syntax
   - [ ] What are the Docker flags required and why
   - [X] ~~How to use inCCsight flags~~
   - [X] ~~Section: Import extra data~~
   - [ ] Section: External masks
- [ ] 'How to interpret data' documentation
- [ ] 'How to develop' documentation: maybe use Confluence? or git docs?
   - [ ] Program structure (Dash framework)
   - [ ] Segmentation and parcellation functions
   - [ ] . . . 

#### Validation
- [ ] Parcel. gray zone study: Make table comparing Parcellation strategy x Mids./Axis/Max points
- [ ] Check which validation was used in each segmentation and parcellation:
   - [ ] Get public data (OASIS?)
   - [ ] Segment and parcellate, compare results

### Bugs/Development

#### Non crucial
- [X] ~~Fix files name bug (segm_roqs_data **.npy** .nii.gz)~~
- [X] ~~Export all structured parcellation data~~
- [X] ~~Fix 'Fissure plot' proportions~~
- [X] ~~Add exit button to Quality and Subject collapse~~
- [ ] Add scalar selection to quality collapse
- [ ] On callback: Update tables before graphs
- [ ] Print configuration before start processing (add comment on how to interrupt program, consider OS)
- [ ] Change dict ids so 'index' is always only the subject id

#### Relevant
- [X] ~~Fix parent folder input bug~~
- [X] ~~Add port selection flag to argparse~~
- [X] ~~Put dropdown title/drops in the same Div~~
- [X] ~~Change tab name and icon~~
- [X] ~~Add button to scatter plots and scatter matrix to show trending lines~~
- [X] ~~Fix 'open_subject_collapse' callback problem with initial callback~~ 
- [X] ~~Fix quality container callback problem with initial callback~~
- [X] ~~Remove quality counter~~
- [X] ~~Quality collapse stuff:~~ 
    - [X] ~~Add 'Restore removed' button~~
    - [X] ~~Add 'Select all' button~~
    - [X] ~~Update plots when 'Remove' is pressed~~
- [X] ~~'Export all data' stuff (use modal?):~~
    - [X] ~~Add 'Group by category' option~~
    - [X] ~~Add 'Include segmentation data' option~~
    - [X] ~~Add 'Include Std.Dev' option~~
- [X] ~~Add .gitignore file and apply it~~
- [ ] Fix reactive layout
    - [X] ~~Fix zoom loading (make it 80%)~~
    - [X] ~~Fix banner in small screens~~
    - [X] ~~Fix subject list/counter card position in small screens~~
    - [ ] Fix subject collapse in small screens
    - [ ] Fix quality collapse in small screens
    - [ ] Fix graph rows in small screens
- [X] ~~Add Loading property to graphs/tables~~
- [X] ~~Implement mask uploading~~
- [X] ~~Make 'Remove subject' button in Subject collapse work~~
- [X] Quality control using statistical outliers
    - [X] Implement outlier detection
    - [X] Indicate quality control parameter in the Quality collapse
- [ ] Fix 'Thickness' function bug
- [ ] Add parcellation visualization to Subject collapse
- [ ] Add p-values to tables
- [ ] When some Subject[category] == NaN, make extra line with 'the rest'

#### Catch/raise Errors
- [X] ~~'No subjects imported'~~

#### Future?
- [ ] Optimize callbacks: try updating only data, not all graph
- [ ] Interactivity: Open subject collapse upon clicking graphs
- [ ] 3D Segmentation and Visualization
- [ ] Make initial .exe file with window
- [ ] Clean code: put css stuff on css file