<a href="https://dei.tecnico.ulisboa.pt/"><img style="float: right;" src="../../res/logodei.png"></a>

# [AGISIT 23/24](https://fenix.tecnico.ulisboa.pt/disciplinas/AGI/2023-2024/1-semestre)

# Lab 4 - Deployment of a cloud-based infrastructure in a Public Cloud (Google Cloud Platform) using automation tools

## Objectives

The end result of this lab experiment will be a fully functioning web infrastructure, composed by several back-end web servers (implemented with NGINX) and one front-end Load Balancer (implemented with haproxy). We will use Terraform to Provision the infrastructure in Google Cloud Platform (GCP), together with the Ansible Configuration Management tool for configuring the compute instances of the infrastructure, install in those instances all of the required applications and packages, deploy the corresponding customized configuration files, and start the respective services. 

In essence, it is the same solution used in previous Lab, but now deployed in a Public Cloud.

<a href="https://dei.tecnico.ulisboa.pt/"><img  src="res/img1.jpg"></a>

## Google Cloud Platform

Instructions for Registration with an Education Credit Coupon

### Introduction

Public Cloud providers, such as Google Cloud Platform (GCP), charge users per resources used and per time. Therefore, the number of instances created, the uptime of those instances, the network components, packet transmissions, disk/storage used, I/O, and special Services, are some of the items charged by the provider. The cost is proportional to the resource utilization.

The Google Cloud Platform Education Grant for the 2023/2024 Academic year allows students of AGISIT (Management and Administration of IT Infrastructures and Services) course of Instituto Superior Técnico, Universidade de Lisboa, to access and use the Platform “freely” during the academic year.

PLEASE NOTE: This Educational Grant does not correspond to the Free Trial of GCP. Students are not required to register any Credit Card.

### Redeeming the Coupon

To redeem the Coupon, students need to Register in the Platform and <span style="color:red; text-decoration: underline">STRICKTLY</span> observe the following conditions:

1.	Each student of the AGISIT course is assigned (individually) a Coupon with a Face Value of $50.00 USD, without requiring to register any payment method;
2.	To Register in GCP, Students will be asked for a name and email address, as illustrated in the figure, which <span style="text-decoration: underline">MUST be their ``student.name@tecnico.ulisboa.pt`` email, i.e., MUST be signed-in in a browser in the **incognito mode** with their Institutional email account of ``@tecnico.ulisboa.pt``, and <span style="color:red">no other</span>!</span> An email message will be sent to that ``@tecnico.ulisboa.pt`` address to confirm those details before a Coupon is sent;
3.	Each Student can only request ONE code per unique email address; Google keeps track of the addresses that have requested Coupons, and can provide that information to the Teachers;
4.	By the time you are reading this Guide, you should have already received by email, addressed to your ``student.name@tecnico.ulisboa.pt`` account, a message containing a dedicated URL that is necessary to request your Google Cloud Platform Coupon. 


5.	To comply with the previous requirement, grab the provided Coupon Code received in email and then  <span style="text-decoration: underline">**open your browser in incognito mode**</span>, and sign in with the ``student.name@tecnico.ulisboa.pt`` email account in the browser;

<a href="https://dei.tecnico.ulisboa.pt/"><img  src="res/img2.jpg"></a>

6.	Open the following URL https://console.cloud.google.com/education, and paste the Coupon CODE received, as illustrated in the following figure: 

<a href="https://dei.tecnico.ulisboa.pt/"><img  src="res/img3.jpg"></a>

7.	After pasting the Coupon code, the page will confirm that it could redeem the Coupon to the Course “Management and Administration of IT”, as illustrated in the following figure, and you just need to Accept and then continue to the Google Cloud Platform Console; If you agree to the terms, click Accept and continue. The credit is added to your GCP Billing account;

<a href="https://dei.tecnico.ulisboa.pt/"><img  src="res/img4.jpg"></a>

8.	At the end of the specified duration for the Coupon (Expiration Date), any unused credit expires and the student’s course GCP Billing account is shut down automatically. A Coupon credit can be used only for the course it was issued for (although students can use GCP resources for one year, up to the total credit amount, on their own experiments...);
9.	In each account you can create Projects (limited number) and share a Project with other members of the team (i.e., with email address matching the domain ``@tecnico.ulisboa.pt``), if needed.

<span style="color:red">IMPORTANT: Be very careful in these steps, as you may fail to redeem the Coupon if you are not signed-in with the ``@tecnico.ulisboa.pt`` email account. Even if you succeed redeeming the Coupon to your private account, it will not allow you to access the Google Cloud Platform with the resources necessary for the Labs. In such case, THERE IS NO WAY TO CORRECT THE ERROR, nor to request another Coupon.</span>.

### Exploring the GCP Console and Creating a Project

You should take the opportunity to explore the GCP Console, as illustrated in the Figure, and for that, there is the Help Menu, which contains a Tutorial, as well as extensive Documentation covering all aspects and Services available.

Your first task is to create a Project. For that purpose, select on the top Menu Bar the Organization/Projects drop down button, that will open a window for selecting and/or creating a Project, as illustrated in the following figure:

<a href="https://dei.tecnico.ulisboa.pt/"><img  src="res/img5.jpg"></a>

Select NEW PROJECT and give it a name, following the pattern <span style="color:magenta">AGISIT-2324-website-XXXXX</span>, where <span style="color:magenta">XXXXX</span> is your IST ID or your Group ID (if sharing with your colleagues). This naming convention is to facilitate identification of each project when using the Provisioning Tools.

<a href="https://dei.tecnico.ulisboa.pt/"><img  src="res/img6.jpg"></a>

The system will then take some time (a minute or more) to create the Project. When complete, you will enter the Project Console (Dashboard).

### The local Git repository for this Lab

Each member of the Group opens a Terminal in their own computer, changes to the "Projects" directory previously created, where the respective Group Repository in the [IST’s GIT platform](https://git.rnl.tecnico.ulisboa.pt) was cloned. The repository of each Group is identified with the format ``team-XX`` in which ``XX`` is the number of the Group in Fenix System.

In that Group Repository, you will find a Directory named ``/gcpcloud``, which contains the files for this Lab experiment.

    
    ├── gcpcloud
       ├── README.md
       ├── ansible-gcp-servers-setup-all.yml
       ├── ansible-load-credentials.sh
       ├── ansible.cfg
       ├── gcphosts
       ├── templates
          ├── haproxy.cfg.j2
          └── index.html.j2
       ├── terraform-gcp-networks.tf
       ├── terraform-gcp-outputs.tf
       ├── terraform-gcp-provider.tf
       ├── terraform-gcp-servers.tf
       └── terraform-gcp-variables.tf

### The Google Cloud SDK

Google Cloud SDK is a set of tools that you can use to manage resources and applications hosted on Google Cloud Platform. These include the gcloud, gsutil, and bq command line tools. A comprehensive guide to the gcloud CLI can be found in https://cloud.google.com/sdk/gcloud/.

The Google Cloud SDK is already installed in the ``mgmt`` node, and so you can use those tools manually for some operations.

To familiarize yourself with the Google Provider in Terraform, you can access the Guide at [Terraform Google Provider](https://registry.terraform.io/providers/hashicorp/google/latest/docs/guides/getting_started).

### Create a Google Cloud fully functional Balanced Web Service

PLEASE NOTE: The following instructions and steps ARE NOT A RECIPE, just a recommended Procedure. Your job is to study the Process to get insight of its purpose, and modify whatever you need in order to ensure that you will arrive to a correctly Provisioned Infrastructure, and a correctly Configured Web Service.

In the local Repository for your Projects, ``team-XX``, you will find a ``Vagrantfile.(docker/vbox)`` and a ``bootstrap-mgmt(-docker).sh`` that will be used to create and configure the Management Node (``mgmt``) that will be used to manage your infrastructures. We will use Ubuntu OS, named “ubuntu/ focal64”, which corresponds to Ubuntu 20.04 LTS. The ``mgmt`` local node contains the Tools needed for Provisioning and Configuring the Infrastructures.

Start your Management node (``mgmt``) with ``vagrant up``. When ready, access the VM with ``vagrant ssh``.

The ``gcpcloud`` folder is where all the definition files for the GCPCloud infrastructure reside, allowing you to run, in several steps, the tasks that successively deploy the infrastructure and configure the corresponding compute instances with the software that sets up a Load Balanced Web site (in practice, "identical" to the one you have created locally in Lab 2, and also in the Private Cloud of Instituto Superior Técnico (VMCloud) in Lab 3.

### 1. Generating the Google Cloud credentials

Similarly to the process you used in Lab 3 for VMCloud, you need to prepare the Security Keys to access the resources in GCP.

For that purpose, you need to enable APIs and services for your Project, by choosing in the Google Cloud Console ``’API & Services’`` and next selecting ``‘Enabled APIs and Services’``, where you can see a button on the top menu for enabling those services, as illustrated in Figure: 

<a href="https://dei.tecnico.ulisboa.pt/"><img  src="res/img7.jpg"></a>


Selecting that button opens a new window for selecting the type of API (as in the following Figure). In that window search for **Compute Engine api**, select it and then click ENABLE.

<a href="https://dei.tecnico.ulisboa.pt/"><img  src="res/img8.jpg"></a>


When the API is enabled (it may take some time...) you can then, in the Google Cloud Console menu, select ``‘IAM and Admin’`` and next ``‘Service Accounts’``. You may then see that a Service Account for the Compute Engine default service account is created.

<a href="https://dei.tecnico.ulisboa.pt/"><img  src="res/img9.jpg"></a>


There, in Actions, You select ``’Manage keys’``, that opens a new windows to select either ``‘Create new key’`` or ``’Upload existing key’``:

<a href="https://dei.tecnico.ulisboa.pt/"><img  src="res/img10.jpg"></a>


Select ``’Create new key’``, which opens a pop-up window in which you select the JSON checkbox, as illustrated in the following Figure, which will download to your computer a Credentials file.

<a href="https://dei.tecnico.ulisboa.pt/"><img  src="res/img11.jpg"></a>


Save the file to the <span style="color:red">gcpcloud</span> folder. <span style="color:red">The Credentials file has your keys to access the GCP service and should be kept safe, and not shared in the git repository.</span>

Please Note: You may need to authorize the Google Cloud SDK (client API), in order to allow controlling the GCP resources from interfaces (APIs) rather than the Dashboard. This API can be invoked in the console of your Management VM (<span style="color:red">mgmt</span>) with the command ``gcloud``, in the project folder <span style="color:red">gcpcloud</span>. The API must be authorized before using it and so, in that <span style="color:red">gcpcloud</span>, you could run the command, as illustrated hereunder, and paste its output (the whole string starting with https://) in a web browser in your host system. You would then be requested to specify your ``@tecnico.ulisboa.pt`` email address in order to ensure that you can be authenticated to the GCP account. Next, as in the following Figure, you should copy the response code, and go back to the <span style="color:red">mgmt</span> console and paste that code in the field Enter verification code:. This authorization is required for tasks such as connecting to the instances via SSH.

    vagrant@mgmt:∼/gcpcloud$ gcloud auth login

    Go to the following link in your browser:

    https://accounts.google.com/o/oauth2/auth?redirect_uri=urn%3Aietf%3 Awg%3Aoauth%3A2.0%3Aoob&prompt=select_acco
    unt&response_type=code& client_id=......www.googleapis.com%2Fauth%2Faccounts.reauth& access_type=offline

    Enter verification code:

<a href="https://dei.tecnico.ulisboa.pt/"><img  src="res/img12.jpg"></a>


### 2. Provisioning the infrastructure
In this step-by-step approach, you will be able to create the infrastructure in the GCP. Go to the <span style="color:red">gcpcloud</span> folder, and there you have several <span style="color:red">.tf</span> files.

<span style="color:red">Please note: All the project files may contain "dummy" values for some variables, and so you MUST very carefully edit the relevant values, so that they are adequate to the project (even file paths may need to be modified...).</span>

Look into the ``terraform-gcp-variables.tf`` and ``terraform-gcp-provider.tf`` files and replace some of the TAGs with the field values corresponding to your project, as well as the name of the Credentials file from Google (note that you may have already there some dummy value that you need to replace).

Check *https://www.terraform.io/docs/providers/google/index.html* to find more information on how to configure these files.

The ``terraform-gcp-variables.tf`` defines variables that are used by other files. Edit this file and replace <span style="color:magenta">XXXXX</span> with the ID of your project (NOTE: this is not the name you gave to your project in the GCP Console. Select the project name at the top in the Google Cloud Console and retrieve the respective ID), for example:

    variable "GCP_PROJECT_ID" { 
        default = "agisit-2223-website-XXXXX-7657685"
    }

You also should check "machine type", in order to know which would be the "most affordable" for your budget. For that purpose, go to <span style="color:lightblue">*Compute Engine Pricing*</span> and look for N1 standard machine types, selecting the Region, for example Frankfurt (europe-west3), where you want to make the deployment. You should see there, for this project, that a ``n1-standard-1`` type is enough. Do not also forget to look at the Zones in <span style="color:lightblue">*GCP Zones*</span>.

You need to also update the image names for your instances, used in the ``terraform-gcp-servers.tf`` file. For that purpose, go to the ``‘Compute Engine’`` section in the Google Cloud Console menu, and select ``‘Images’``. Search for ``‘ubuntu’``, and copy the name of the Ubuntu (Focal 20.04 LTS) image.

With that step done, you can now initialize Terraform, in order to eventually satisfy some plugin requirements:

    vagrant@mgmt:∼/gcpcloud$ terraform init

As you can observe by studying the files ``terraform-gcp-servers.tf`` and ``terraform-gcp-networks.tf``, your infrastructure code is written (or, to be rigorous, the infrastructure is declared), by defining the desired resources and their characteristics.

You just need to make it live in the Google Cloud. Terraform “talks” to the Google Cloud APIs and makes sure that the planned infrastructure is always up-to-date with what you described in the code of the configuration files.

Before making it live, you are supposed to create a Plan, i.e., a process that compares your assumed **current state**, with the one declared in those configuration files, using API calls that fetch the current state from the Google Cloud Platform. Once you are happy with the Plan output, you Apply it, and if any changes are scheduled, they are actually performed.

So, let’s go and create the Plan with the following command, resulting in a long list something similar to:

    vagrant@mgmt:∼/gcpcloud$ terraform plan

To execute the Plan and create the infrastructure, run Apply:

    vagrant@mgmt:∼/gcpcloud$ terraform apply

The output of Terraform can be viewed again with the command ``output``.

Once the command finishes, Terraform will create a new ``terraform.tfstate`` file. This file keeps the current state of the deployed infrastructure, and it is a 1:1 mapping of your deployed infrastructure, meaning that if you change/remove resources form the configuration files, they will be removed from your infrastructure and if you add/change resources to the configuration files, when you run the command Apply those changes will be reflected to the infrastructure.

Note the last lines of the apply command. They print out the public IP addresses of the instances created.

Please note: In case you receive errors similar to the following, then you may just need to select some other [GCP Zone](https://cloud.google.com/compute/docs/regions-zones). Change that in the ``terraform-gcp-variables.tf`` and Plan/Apply again.

    Error: Error waiting for instance to create: 

    The zone 'projects/agisit-2324-XXXXX/zones/europe-west3-c' does not have enough resources available to fulfill the request.  

    Try a different zone, or try again later.

### 3. Configuring GCP Instances with Ansible
Now that the infrastructure is (hopefully) created and deployed in Google Cloud Platform, in order for Ansible to access the machines and configure them, there is the need to populate the INVENTORY file, in this case named ``gcphosts``, present in the same project directory, as well as to edit the ``mgmt`` system ``/etc/hosts`` file with the IP addresses and names of the servers (retrieved from the output of ``‘terraform apply’``).

### 4. Test Communication with remote Instances
In order to ensure that you can reach the remote instances created and provisioned in Google Cloud Platform, you should execute two tests. The first one is just a simple PING using ICMP protocol. The other test is an Ansible ad-hoc “Ping-Pong“ command.

As for the following example, execute those tests to all the instances that you provisioned with Terraform.

    vagrant@mgmt:∼/gcpcloud$ ping balancer

    vagrant@mgmt:∼/gcpcloud$ ansible targets -m ping

### 5. Configuring GCP Instances with Ansible
The Ansible **Playbook** for this last step has three **Plays**. The first **Play** contains pre-configuration of the server instances, in order to insert the SSH key for “passwordless”, and to allow remote operation without requiring direct user input.

The second **Play** includes the tasks to install the web server program “NGINX” in all Web nodes and adapt the corresponding configuration files, ensuring in the end that the web service is duly started.

The third **Play** includes the tasks to install the “haproxy” program in the Load Balancer server, as well as the corresponding configuration file, ensuring that the Load Balancer service is duly started.

The Playbook to use for this step is the ``ansible-gcp-servers-setup-all.yml``, which is **almost identical** to the one you have already used in the previous Lab.

Due to possible recent changes in some of the tools used, as well as the Operating System of the Instances, you MAY need to modify some lines in the configuration files provided in your Group Repository. Please note also that the Lab Guide IS NOT A RECIPE to strictly follow. As already said, it is of your Responsibility to ensure that you successfully deploy the infrastructure and the Service (the Web Service). For that to happen, you need to make all the necessary adjustments in configuration files, in Playbooks, etc.

HINT 1: The files in which you may need to verify having the adequate "variables" defined or adequate configurations are:

-	The ``haproxy.cfg.j2`` template file
-	The ``index.html.j2`` template file
-	The ``gcphosts`` inventory file
-	The ``ansible.cfg`` configuration file
-	The ``terraform-gcp-variables.tf`` file
-	The ``terraform-gcp-provider.tf`` file
-	The ``terraform-gcp-servers.tf`` file, to change the server instances desired
-	The ``ansible-gcp-servers-setup-all.yml`` Playbook, to adapt for adequate "variables", etc.

So, having done some necessary changes, go ahead and play it:

    vagrant@mgmt:∼/gcpcloud$ ansible-playbook ansible-gcp-servers-setup-all.yml

The tasks in the three **Plays** will take some time, so be patient and wait a few minutes for them to complete. Analyze the returned information (quite large) to see what was performed (or not?).

In case you get errors in some tasks, try to figure out what are the causes, then correct the configuration files corresponding to the failed tasks, and play again the **Playbook**. Repeat the procedure until success.


### 6. Test the Deployed Infrastructure
If everything went smoothly, it means that you have now your Infrastructure created, with the servers running and providing services.

You can now use a web browser in whatever system to observe the Web site, and do the following:

-	Open a web browser, write the URL http://ip-of-the-balancer and hit return. You should be connected to the web site, through the Load Balancer, and one of the web servers should have served your request (the name of the web server and its IP address are shown).
-	Hit the refresh button on the web browser. Did something change? If so, repeat the refresh several times and observe the changes.
-	Open a second browser tab and navigate to the statistics page of the Load Balancer at http://ip-of-the-balancer/haproxy?stats.
-	Going back to the first tab, Hit the refresh button on the web browser several times, and then go to the second tab and verify the changes in the counters.

### 7. Finish the Experiments

To clean the environment (destroy created networks, security groups and instances) run ``terraform destroy``. Make sure the infrastructure has been destroyed by checking with ``terraform refresh`` and checking it manually on the Google Cloud Platform Dashboard.

<div style="border: solid 10px black;">
    <span style="color:red; font-size:30pt;">
        DO NOT FORGET THIS STEP: If you leave resources running, Google will continue to take $$ CASH $$ out of your credit!
    </span>
</div>

When finished with the experiment, Stop the ``mgmt`` Virtual Machine and verify the global state of all active Vagrant environments on the system.

## LAB 4 Reporting

<span style="text-decoration: underline">The Report must be a PDF file submitted to Fenix, in project **AGISIT-LAB4**.</span> 

The name of the file **must** be ``LAB4-team-XX.pdf``, in which ``XX`` is the number of the Group in Fenix.

There is only one report for each group, produced collaboratively, and needs to be submitted by just one member of the group (any one).

<span style="color: red; text-decoration: underline">The deadline for this submission is Sunday, October 1, 2023, by 11h59 pm.</span>

The report’s format is very simple:

-	Number and name of each active member of the group (this is to double check the composition of the groups, since sometimes there are changes that are not reflected in Fenix);
-	The list of 10 questions below, each followed by the respective answer, with a formatting that is not enforced but that must be easy to read (clearly separating question-answer pairs);
-	The answers are to be written preferably in English, but can also be written in Portuguese, as long as it can be understood by all the members of the group;
-	Together with this script, you will find a MS-Word template for this report (file ``LAB4-team-XX.docx``), which you can edit and use to fill in your answers. Then save it as PDF and submit it to Fenix.

**Questions**
**Provisioning the Infrastructure with Terraform**

**Q01:** When you ran the command ``terraform init``, which plugins were installed? (You can copy the result of the command to insert in your report).

**Q02:** Analyze briefly the ``terraform-gcp-servers.tf`` and interpret its purpose.

**Q03:** Analyze briefly the ``terraform-gcp-variables.tf`` and interpret its purpose.

**Q04:** If you would need more Web servers, where and how would you declare that intention (with Terraform)?

**Q05:** Which other files appeared in the ``gcpcloud`` folder after running ``terraform apply`` for your infrastructure?

**Q06:** After creating the infrastructure with Terraform, you needed to modify the ``gcphosts`` inventory. What was changed in that file, and what was the purpose?

**Deploy and Configure the Web Service with Ansible**

**Q07:** After creating the infrastructure with Terraform, you have tested the communication with the remote instances using an Ansible ad-hoc command. Copy the result into your report. Was the result successful? In case of positive answer, can you explain why it worked, i.e., how was Ansible capable of establishing a session with the remote instances?

**Q08:** Which files did you had to modify, so that Terraform and Ansible could Provision and Configure correctly the instances? Explain in detail which were the modifications.

**Q09:** When the system was fully deployed, when hitting the refresh button on the web browser with the address of the Load Balancer, What changed? Describe those changes and interpret why they happened (if indeed that was the case). Which IP addresses of the instances were Shown, and what do they correspond to?

**Destroying the Infrastructure**

**Q10:** When you ran ``terraform destroy``, what was the result after you have confirmed the question "Do you really want to destroy all resources?" Copy those results to your report. After the destruction, looking at the Google Cloud Platform Dashboard, namely in the ACTIVITY tab, which information is displayed so that you are sure the resources have really been destroyed?

