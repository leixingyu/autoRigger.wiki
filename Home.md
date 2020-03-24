a newer version of Auto-rigger will be delivered based on my previous project (Modular Auto Rigger). The new version of this autoRigger will support quadruped creature (without the face). I will also do the optimization of the previous version.
 
## 16-Week schedule (1/10/20-5/1/20):
 
* week1    proposal
* week2    quadruped friendly rigging tutorial part 1
* week3    quadruped friendly rigging tutorial part 2
* week4    quadruped friendly rigging tutorial part 3
* week5    quadruped manual rigging practice
* week6    quadruped manual demo (milestone 1)
* week7    tail component
* week8    front limb segment
* week9    back limb segment (milestone 2)
* week10  spring break
* week11  spine segment
* week12  neck segment
* week13  UI design and integration
* week14  debugging and testing (milestone 3)
* week15  animation test
* week16  project complete


## System Overview:

### Module: the basic blocks that build the rig

**Example**: 
* base module
* finger module
* limb module
* spine module
* head module

### Template: the commonly used rig segment that consists of more than one module

**Example**:
* hand template (N* finger + 1* base)
* arm template (1* hand + 1* limb)
* leg template (1* foot + 1* limb)
* biped template (2* arm + 2* leg + 1* spine + 1* head)

## UI:

![](https://github.com/sheldonlei/autoRigger-Human/blob/master/img/ui.PNG)

## Reference:

Modular rigging document:

https://sites.google.com/site/mayariggingwiki/rigging-notes/modular-rigging

https://sites.google.com/site/mayariggingwiki/rigging-notes/modular-rigging/modular-procedural-rigging

Useful modular rigging system:

https://github.com/nilouco/dpAutoRigSystem/tree/master/dpAutoRigSystem

Rigging tutorial:

https://www.riggingdojo.com/quadruped-friendly-rigging/


