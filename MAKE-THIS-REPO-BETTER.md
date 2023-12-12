# MARLVERSE TODO LIST

### 1. Rewrite memory
- get rid of inheritance
- replay memory holds rollout trajectories
- ray compatible

~~ ### 2. Refactor Cortex ~~
~~ - extract common stuff into core ~~
~~ - implement child node that derives from Cortex core ~~

### 3. Refactor Tuner as Worker
- Rename Tuner to Worker
- Move Worker's common parts into worker core
- ray compatible

### 4. Implement new Tuner mechanizm
- Implement new Tuner mechanizm for ray 

### 5. Connect to ray
- self explanatory

### 6. Fix docker
- make this work
- the issue with docker was raised in the pymarl repo: https://github.com/oxwhirl/pymarl/issues/157

### 7. Rewrite evaluator
- Boilerplate code
- Bad logging
- Overall mess

### 8. Rewrite logger
- Overall mess

### 9. Migrate to SMACV2
- Add SMACV2 support 
- Link: https://github.com/oxwhirl/smacv2

### 10. Add GPU and MPS acceleration
- once ray is integrated make sure MPS and GPU can be utilised for compute 
