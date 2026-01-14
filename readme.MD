# AWS EC2 Instance

This module creates EC2 Instance

### Inputs

* ami_id - (optional) Defaults to ```ami-0220d79f3f480ecf5```
* Instance type - (mandatory) user must supply either t3.micro | small | medium
* sg_ids - (mandatory) user must supply a list of security group IDS to attach EC2 Instance
* tags - (optional) user can supply the tags attach to EC2 Instance

### Outputs
* public-ip - public ip of the instance created
* private_ip - private IP of the instance created
* instance_id - Ibnstance ID created