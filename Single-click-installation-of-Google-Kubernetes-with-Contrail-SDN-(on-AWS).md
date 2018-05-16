# Google Kubernetes with Contrail SDN

This tutorial walks you through the installation of Google's container orchestration platform Kubernetes (a.k.a K8s) with Contrail SDN as the CNI on Amazon Web Services (AWS). 

It leverages AWS's CloudFormation to launch the stack & takes approximately 10 minutes for the total installation to complete. The stack builds

* Kubernetes v1.9
* Contrail Networking CNI 5.0

# Prerequisites

* [Create](https://portal.aws.amazon.com/billing/signup#/start) an AWS account if you don't have one. Else [Login](https://aws.amazon.com/console/)

* [Subscribe](https://aws.amazon.com/marketplace/pp/B00O7WM7QW) to CentOS AMI on AWS marketplace

# Installation

* Click on the button below to launch the stack in AWS

     <a href="https://us-west-1.console.aws.amazon.com/cloudformation/home?region=us-west-1#/stacks/create/review?filter=active&templateURL=https:%2F%2Fs3-us-west-1.amazonaws.com%2Fcontrail-dev-ops%2Fk8s-contrail-stack-5.yaml&stackName=k8s-stack" target="_blank"><img alt="Launch Stack" src="https://cdn.rawgit.com/buildkite/cloudformation-launch-stack-button-svg/master/launch-stack.svg"></a>

* Once you click on the button, you will be navigated to AWS CloudFormation page. Enter the parameters

  ![launch-stack](https://github.com/savithruml/cloud-ops/blob/master/aws/cloudformation/k8s/images/1-launch-stack.png)

    **NOTE:** You can leave most of the parameters set to default

       InstanceType:
         Description: EC2 instance type
         Default: t2.xlarge

       VpcCIDR:
         Description: CIDR block for the VPC
         Default: 10.10.0.0/16

       SubnetCIDR:
         Description: CIDR block for the VPC subnet
         Default: 10.10.10.0/24
    
       MasterIPv4Address:
         Description: Master instance's IPv4 Address
         Default: 10.10.10.10

       MinionIPv4Address:
         Description: Minion instance's IPv4 Address
         Default: 10.10.10.11
   
       SSHLocation:
         Description: Allow access to EC2 instances from
         Default: 0.0.0.0/0

       InstancePassword:
         Description: Password for the instances

       ContrailBuild:
         Description: Contrail build information
         Default: 5.0

       ContrailRegistry:
         Description: Registry to pull Contrail containers
         Default: hub.juniper.net/contrail
    
       ContrailRegistryUsername:
         Description: Registry username
    
       ContrailRegistryPassword:
         Description: Registry password

* Wait for the stack to complete. You can monitor the resource creation by clicking on the **Events** tab
  
  ![monitor-stack](https://github.com/savithruml/cloud-ops/blob/master/aws/cloudformation/k8s/images/2-monitor-stack.png)

* Once stack create is complete, obtain the URLs to the dashboards (WebUI) of both Kubernetes & Contrail. The URL's are listed in the **Outputs** tab of AWS CloudFormation

  ![complete-stack](https://github.com/savithruml/cloud-ops/blob/master/aws/cloudformation/k8s/images/3-complete-stack.png)

* Verify all Contrail pods are running healthy, by logging into Kubernetes & Contrail dashboards

    **_Kubernetes Dashboard > Namespace > contrail > Workloads > Daemon Sets_**

  ![contrail-pods](https://github.com/savithruml/cloud-ops/blob/master/aws/cloudformation/k8s/images/4-kubernetes-dashboard.png)

    **_Contrail Dashboard > Monitor > Infrastructure > Dashboard_**

  ![contrail-webui](https://github.com/savithruml/cloud-ops/blob/master/aws/cloudformation/openshift/images/7-contrail-webui.png)

  ![contrail-status](https://github.com/savithruml/cloud-ops/blob/master/aws/cloudformation/openshift/images/9-contrail-status.png)

* Enable SNAT on the pod network, by logging into Contrail dashboard

    **_Contrail Dashboard > Configure > Networking > Networks > default-domain > default> k8s-default-pod-network (edit)_**

  ![enable-snat](https://github.com/savithruml/cloud-ops/blob/master/aws/cloudformation/openshift/images/10-enable-snat.jpg)

* Try the below labs (Use **_kubectl_** instead of **_oc_**)

    1. [LAB-2: Expose highly scalable apps using OpenShift & Contrail SDN](https://s3-us-west-1.amazonaws.com/contrail-labs/usecase-2-openshift-ingress.pdf)
    2. [LAB-3: Secure highly scalable apps using OpenShift & Contrail SDN](https://s3-us-west-1.amazonaws.com/contrail-labs/usecase-3-openshift-network-policy.pdf)