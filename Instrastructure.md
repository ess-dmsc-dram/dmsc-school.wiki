This page is about how the infrastructure is set for the summer school.

> Empty ticker means not implemented yet. Should be connected to the issue or jira ticket.

## Hardware Requirement

| Platform | Memory | Cores | Number of Instances |
| -------- | ------ | ----- | ------------------- |
| VISA(visa.ess.eu) | 16 GB | 4 | 20 students + 1~3 teachers |

## Student Accounts

Students can be invited to ESS User Office and create their ess account from ORCID ID.
- [ ] They should be added to a proposal under `workshop` instrument. ([DST ticket #151](https://jira.ess.eu/plugins/servlet/desk/portal/56/DST-151))
- [ ] Once they are added to a proposal the students can log into the VISA.

> ESS account is not strongly bound with ORCID ID once it's created.

## Environment Setting
- [ ] DMSC summer school conda environment [#126](https://github.com/ess-dmsc-dram/dmsc-school/issues/127) with all requirements installed from [requirements.txt](https://github.com/ess-dmsc-dram/dmsc-school/blob/main/requirements.txt)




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
