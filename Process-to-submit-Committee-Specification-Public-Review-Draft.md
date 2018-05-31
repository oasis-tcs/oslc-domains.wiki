Since the Domains TC is going to be managing a significant number of documents through the OASIS process, it will be helpful to summarize that process here.

## OASIS Specification Lifecycle

The [OASIS Specification Lifecycle](http://docs.oasis-open.org/templates/TCHandbook/content/tcprocess/standardsapprovalprocess/specificationlifecycle.htm) consists of:

- [ ] [Working Draft](http://docs.oasis-open.org/templates/TCHandbook/content/tcprocess/standardsapprovalprocess/workingdraft.htm)
* [Committee Draft](http://docs.oasis-open.org/templates/TCHandbook/content/tcprocess/standardsapprovalprocess/committeedraft.htm)
* [Public Review Draft](http://docs.oasis-open.org/templates/TCHandbook/content/tcprocess/standardsapprovalprocess/publicreview60day.htm)
* [Committee Specification](http://docs.oasis-open.org/templates/TCHandbook/content/tcprocess/standardsapprovalprocess/committeespecification.htm)
* [OASIS Standard](http://docs.oasis-open.org/templates/TCHandbook/content/tcprocess/standardsapprovalprocess/oasisstandard.htm)

Each of these document states results in content being published in the [OSLC Domains TC](https://www.oasis-open.org/apps/org/workgroup/oslc-core/) [Approved Documents folder](https://www.oasis-open.org/apps/org/workgroup/oslc-domains/documents.php?folder_id=3183). The TC administrator publishes the documents in this folder after the Full or Special Majority Vote of the TC to approve the documents for publications. 

This document summarizes the process, using the OSLC Requirements Management 2.1 Specification Committee Specification Public Review Draft 01 as an example.

1. Complete any changes to the specification and update the specification stage, revision, and this, previous and latest version URLs as needed. Checkin to SCM and optionally tag the version. This is useful to automate capturing the differences.

1. Use ReSpec to generate a snapshot of the final HTML document and name the result according to [OASIS naming directives](http://docs.oasis-open.org/specGuidelines/ndr/namingDirectives.html). Then Use Firefox with the Adobe plugin to generate the PDF files, edit the PDF files and add the required footer.
 
1. Prepare the oslc-rm-csprd01.zip file containing the authoritative HTML and PDF published documents - the date should be on or about the date the documents were published. Since this will require a Full Majority Vote, the date will need to be the exact date that the approval ballot closes. We can coordinate that in advance.  

2. Send the oslc-cm-cs01.zip file to OASIS TAB (you and/or Paul) to get feedback

Not strictly necessary but certainly no problem checking with Paul and me. If any of the front page metadata needs adjusting during publication, we can work on that with you at that stage. 

3. Apply any required updates and recreate the updated  oslc-cm-cs01.zip file, this is the content that will be published

4. Checkin all changes necessary to create the  oslc-cm-cs01.zip file and tag the resources in SCM to preserve a baseline of the published resources.

5. Hold TC simple majority vote on motion to approve CSPRD01 as CS01 referencing the reviewed CSPRD01 documents (this could be done earlier in the process):
I move to approve the Chair requesting that TC Administration hold a Special Majority Ballot to approve OSLC Change Management Version 3.0. contained in http://docs.oasis-open.org/oslc-domains/cm/v3.0/csprd01/part1-change-mgt/cm-v3.0-csprd01-part1-change-mgt.htmlas a Committee Specification.

The TC motion is to request the Special Majority Vote. It is the SMV that I run for you that approves teh CS01. The closing date of that ballot is also the date that will be on the published spec. Again, we can work out the timing in advance so that you don't have to go back and change the files after the vote.   


6. Once the TC vote closes (if its electronic) Request a Special Majority Vote to approve a Committee Specification.  This requries:
* Title and version of the CSD to be approved
* URL of comment resolution log
* link to TC meeting minutes where the motion to approve passed (or link to approved electronic ballot)

Right.  

7. Once the special majority vote closes and is approved, update the dates in the oslc-cm-cs01.zip file contents to be the date the special majority vote was approved.

Again, we should be able to coordinate all that in advance.  

8. request that the TC Administrator Publish a Committee Specification

Actually, I'll probably do that step for you. If you beat me to the punch, feel free. But typically, once I get the notice that the ballot closed, I go ahead and open the Publish CS ticket on behalf of the TC. 
 

I believe the zip file to be published will be added to the TC's Approved Documents as well as published in the OASIS public docs library.

Actually, we link from the TC's Approved Documents folder to the docs.oasis-open.orgpublic docs library. So that the official version is in one place. I will also add an entry for the CS to the OASIS Standards page. See for example https://www.oasis-open.org/standards#oslc-core-v3.0  


How do I provide you with the final oslc-cm-cs01.zip file to be added to the TC's approved documents and published? I didn't see any way to attach it to the  Publish a Committee Specificationrequest.

I will use the link to the zip that is in the ballot.  