Deployment:
->Run CI/CD jenkins pipeline in develop
https://jenkins-behavioural-scoring-dev.apps.ukdev03.paas1.private.gamma.tlzproject.com/job/experience-behavioural-scoring/job/experience-behavioural-scoring/job/develop/

->merge develop into mastar if the above pipeline doesn't have any issues, set repository back to develop after merging
-> Build with Parameters -> Run the CI/CD release pipeline 
https://jenkins-behavioural-scoring-dev.apps.ukdev03.paas1.private.gamma.tlzproject.com/job/experience-behavioural-scoring/job/experience-behavioural-scoring-release/

-> If it fails at Merge Master to Development GIT, manually we have to Fetch the changes from origin
origin to master PUSH, master to develop and push the change
pom.xml will be updated with new SNAPSHOT version 


-> GO back to develop -> Scan Multibranch Pipeline Now -> Stop develop and v10 pipelines
->CI/CD jenkins pipeline in develop
https://jenkins-behavioural-scoring-dev.apps.ukdev03.paas1.private.gamma.tlzproject.com/job/experience-behavioural-scoring/job/experience-behavioural-scoring/job/develop/