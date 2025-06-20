This page is about how the infrastructure is set for the summer school.

# QnA
- How much computing resource: 16G Mem 4 Cpus per instance, up to 20 students.
- Are we using VISA? - Yes (visa.ess.eu - hopefully before ICNS, old one also works)
- Can we have the DMSC (summer school) environment?
- We can make a new instrument on the system. - https://jira.ess.eu/plugins/servlet/desk/portal/56/DST-151
- [ ] Accounts for students to User Office, VISA and Scicat <br>
      [25.06.19]<br>
       Creating user account on the user-office doesn't seem to be enough to have an account to the VISA.<br>
       Also for scicat (staging was accessible with the external ID)<br>
     *Once their accounts are added to a certain proposal ID, and then they can log into the VISA.<br>
     *OrcID is only used for creating account, not for the rest.


- [ ] SFTP file transfer(sftp.esss.dk) again? or can we mount specific proposal folder (with the whole path) to the VISA instance...? so that we can simply copy files to the location and do not worry about the path and everything...<br>
  *We will use copy in VISA and SFTP is also available

    - [ ] Having to have to know where the files goes in the storage (permanent file path) is too delicate...
          (But for summer school it could be hard-coded by us...)
    - [ ] Uploading simulation data -> Where? Can you have `simulated` dataset maybe...? or should it be considered raw data some how...?
           We'll just use `derived` folder...
    - [ ] Uploading derived data -> Where?<br> 
          We will have `/proposal_id/derived/USER_ID/` folders.<br>
          They will not have `scratch` since it's only for DMSC accounts.
      *data will be stored in `/ess/scicat/` instead of `/ess/data` at some point... it'll not affect this year's summer school.
      *Instructors should be able to set up the derived data folder structure for students. - https://github.com/ess-dmsc-dram/dmsc-school/issues/126

- [ ] How to deploy/update notebook in the VISA instance<br>
      Maybe copy under each students derived folder...?<br> (when we do #126)
      Or populate home directory with certain notebooks...? (when instance is created)
      **We'll just git clone it when we set up the derived folder.**

- We need conda environment for the summer school. https://github.com/ess-dmsc-dram/dmsc-school/issues/127
