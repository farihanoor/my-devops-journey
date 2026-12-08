### What is DevOps?
DevOps is a culture and set of practices that improves an organization's ability to deliver applications quickly and reliably. It does this through four things:
1. **Automation**: remove manual steps from building, testing and deploying.
2. **Quality**: make sure faster delivery doesn't mean worse software.
3. **Monitoring / observability**: know straight away when something breaks.
4. **Continuous testing**: check at every step that everything works as expected.

DevOps is not just CI/CD. CI/CD is one part of the automation pillar.

**My interview answer:** "DevOps is a culture of improving application delivery by making sure there is proper automation, quality is maintained, and continuous monitoring and testing are in place."

### Before DevOps (about 10 years ago)
Getting code from a developer's laptop to customers was manual and involved many separate people:
1. **Developer**: writes the code and pushes it to a shared repository (SVN/CVS).
2. **System admin**: creates the server (on VMware, OpenStack or bare metal; little cloud back then).
3. **Server admin**: installs the application server on it.
4. **Build and release engineer**: deploys the app onto the server.
5. **Tester**: tests the app on that server.
6. **Build and release engineer**: promotes it to staging (pre-production), then to production.

Because every step was manual and handed between teams, a release could take 10 days or more.

### Why DevOps
- Manual work and hand-offs between teams made delivery slow.
- DevOps automates the path from code to production, so a fix or feature can reach customers in hours or days instead of weeks. For example, a security patch for a phone needs to go out fast.
- A DevOps engineer's goal: if a release takes 2 weeks, cut it to 1 week, and keep cutting, without losing quality.

### Why it's a culture, not just tools
- It's one team working together instead of separate teams passing work along.
- New tools keep coming. A DevOps engineer needs the mindset to adopt a better tool or process when it improves delivery: continuous improvement.

### How I'd introduce myself 
"I work in IT support, where I troubleshoot systems and help keep services running. I hold the AWS Solutions Architect – Associate, Terraform Associate, AZ-900 and Security+ certifications, and I'm building hands-on DevOps skills: automation, CI/CD, containers, Kubernetes and monitoring. My support background means I'm used to handling incidents and thinking about reliability, which is what monitoring and observability are about."

### Software Development Life Cycle (SDLC)
SDLC is the standard process the software industry follows to design, develop and test software. The goal is to deliver a high quality product. Every company follows it, whether they run on cloud or on premises.

It is drawn as a circle because the whole cycle repeats for every new feature.

Example: an online clothing store that only sells men's and women's clothes decides to add a kids' section.

**The 6 stages**
1. **Planning:** gather requirements from customers. Usually done by a business analyst or product owner. Example: how many customers want kids' clothes, and for which age range? If nobody is interested, the idea can be dropped here.
2. **Defining:** write the requirements up clearly in an SRS (Software Requirement Specification) document, with the data collected in planning.
3. **Designing:** senior engineers or an architect create the design.
   * **HLD (high level design):** the overall system. Should it scale (more traffic at Christmas)? Be highly available? Which database? How many replicas?
   * **LLD (low level design):** the details. Which modules and functions to use, what arguments each function takes and what it returns.
4. **Building:** developers write the code from the design and Jira stories, get it reviewed by teammates, then push it to Git.
5. **Testing:** the code is deployed to a staging or test server, and the QE (quality engineering) team tests it.
6. **Deployment:** if testing passes, the app is promoted to the production server, where customers use it.

**Where DevOps fits**
* A DevOps engineer focuses on the last 3 stages: **building, testing and deployment**.
* The job is to automate these stages so the code goes from Git to production without manual steps. More automation means faster, more reliable delivery.
* A DevOps engineer doesn't build, test or deploy by hand. They write the automation that does it.

**Agile:** most companies run the SDLC in short sprints. A small piece of work goes through all 6 stages, then the next piece starts, instead of finishing all the planning first.

**Mindset:** when learning any tool, ask "how would this improve my organization's delivery?" A popular tool isn't always the right fit, and a DevOps engineer should be able to recommend against it.

**My interview answer:** "The SDLC stages are planning, defining, designing, building, testing and deployment. As a DevOps engineer, I focus on automating and improving the building, testing and deployment stages."