# Software Requirements Specification

# Version 1.0

# \<\<Annotated Version\>\>

# April 15, 2004

# Web Publishing System

# Joan Teamleader

# Paul Adams

# Bobbie Baker

# Charles Charlie

# Submitted in partial fulfillment

# Of the requirements of

# CS 310 Software Engineering

\<\<Any comments inside double brackets such as these are _not_ part of this SRS but are comments upon this SRS example to help the reader understand the point being made.

Refer to the SRS Template for details on the purpose and rules for each section of this document.

This work is based upon the submissions of the Spring 2004 CS 310. The students who submitted these team projects were Thomas Clay, Dustin Denney, Erjon Dervishaj, Tiffanie Dew, Blake Guice, Jonathan Medders, Marla Medders, Tammie Odom, Amro Shorbatli, Joseph Smith, Jay Snellen, Chase Tinney, and Stefanie Watts. \>\>

# Table of Contents

[Table of Contents i](# __RefHeading___ Toc77487619)

[List of Figures ii](# __RefHeading___ Toc77487620)

[1.0. Introduction 1](# __RefHeading___ Toc77487621)

[1.1. Purpose 1](# __RefHeading___ Toc77487622)

[1.2. Scope of Project 1](# __RefHeading___ Toc77487623)

[1.3. Glossary 2](# __RefHeading___ Toc77487624)

[1.4. References 2](# __RefHeading___ Toc77487625)

[1.5. Overview of Document 2](# __RefHeading___ Toc77487626)

[2.0.Overall Description 4](# __RefHeading___ Toc77487627)

[2.1System Environment 4](# __RefHeading___ Toc77487628)

[2.2Functional Requirements Specification 5](# __RefHeading___ Toc77487629)

[2.2.1Reader Use Case 5](# __RefHeading___ Toc77487630)

[Use case: Search Article 5](# __RefHeading___ Toc77487631)

[2.2.2Author Use Case 6](# __RefHeading___ Toc77487632)

[Use case: Submit Article 6](# __RefHeading___ Toc77487633)

[2.2.3Reviewer Use Case 7](# __RefHeading___ Toc77487634)

[Use case: Submit Review 7](# __RefHeading___ Toc77487635)

[2.2.4Editor Use Cases 8](# __RefHeading___ Toc77487636)

[Use case: Update Author 8](# __RefHeading___ Toc77487637)

[Use case: Update Reviewer 9](# __RefHeading___ Toc77487638)

[Use case: Update Article 9](# __RefHeading___ Toc77487639)

[Use case: Receive Article 10](# __RefHeading___ Toc77487640)

[Use case: Assign Reviewer 11](# __RefHeading___ Toc77487641)

[Use case: Receive Review 11](# __RefHeading___ Toc77487642)

[Use case: Check Status 12](# __RefHeading___ Toc77487643)

[Use case: Send Response 12](# __RefHeading___ Toc77487644)

[Use case: Send Copyright 13](# __RefHeading___ Toc77487645)

[Use case: Remove Article 14](# __RefHeading___ Toc77487646)

[Use case: Publish Article 14](# __RefHeading___ Toc77487647)

[2.3User Characteristics 15](# __RefHeading___ Toc77487648)

[2.4Non-Functional Requirements 15](# __RefHeading___ Toc77487649)

[3.0.Requirements Specification 17](# __RefHeading___ Toc77487650)

[3.1External Interface Requirements 17](# __RefHeading___ Toc77487651)

[3.2Functional Requirements 17](# __RefHeading___ Toc77487652)

[3.2.1Search Article 17](# __RefHeading___ Toc77487653)

[3.2.2Communicate 18](# __RefHeading___ Toc77487654)

[3.2.3Add Author 18](# __RefHeading___ Toc77487655)

[3.2.4Add Reviewer 19](# __RefHeading___ Toc77487656)

[3.2.5Update Person 19](# __RefHeading___ Toc77487657)

[3.2.6Update Article Status 20](# __RefHeading___ Toc77487658)

[3.2.7Enter Communication 20](# __RefHeading___ Toc77487659)

[3.2.8Assign Reviewer 21](# __RefHeading___ Toc77487660)

[3.2.9Check Status 21](# __RefHeading___ Toc77487661)

[3.2.10Send Communication 22](# __RefHeading___ Toc77487662)

[3.2.11Publish Article 22](# __RefHeading___ Toc77487663)

[3.2.12Remove Article 23](# __RefHeading___ Toc77487664)

[3.3Detailed Non-Functional Requirements 23](# __RefHeading___ Toc77487665)

[3.3.1Logical Structure of the Data 23](# __RefHeading___ Toc77487666)

[3.3.2Security 25](# __RefHeading___ Toc77487667)

[Index 26](# __RefHeading___ Toc77487668)

# List of Figures

[Figure 1 - System Environment 4](# __RefHeading___ Toc77487669)

[Figure 2 - Article Submission Process 6](# __RefHeading___ Toc77487670)

[Figure 3 - Editor Use Cases 8](# __RefHeading___ Toc77487671)

[Figure 4 - Logical Structure of the Article Manager Data 23](# __RefHeading___ Toc77487672)

# 1.0. Introduction

## 1.1. Purpose

The purpose of this document is to present a detailed description of the Web Publishing System. It will explain the purpose and features of the system, the interfaces of the system, what the system will do, the constraints under which it must operate and how the system will react to external stimuli. This document is intended for both the stakeholders and the developers of the system and will be proposed to the Regional Historical Society for its approval.

## 1.2. Scope of Project

This software system will be a Web Publishing System for a local editor of a regional historical society. This system will be designed to maximize the editor's productivity by providing tools to assist in automating the article review and publishing process, which would otherwise have to be performed manually. By maximizing the editor's work efficiency and production the system will meet the editor's needs while remaining easy to understand and use.

More specifically, this system is designed to allow an editor to manage and communicate with a group of reviewers and authors to publish articles to a public website. The software will facilitate communication between authors, reviewers, and the editor via E-Mail. Preformatted reply forms are used in every stage of the articles' progress through the system to provide a uniform review process; the location of these forms is configurable via the application's maintenance options. The system also contains a relational database containing a list of Authors, Reviewers, and Articles.

## 1.3. Glossary

| **Term** | **Definition** |
| --- | --- |
| Active Article | The document that is tracked by the system; it is a narrative that is planned to be posted to the public website. |
| Author | Person submitting an article to be reviewed. In case of multiple authors, this term refers to the _principal author_, with whom all communication is made. |
| Database | Collection of all the information monitored by this system. |
| Editor | Person who receives articles, sends articles for review, and makes final judgments for publications. |
| Field | A cell within a form. |
| Historical Society Database | The existing membership database (also HS database). |
| Member | A member of the Historical Society listed in the HS database. |
| Reader | Anyone visiting the site to read articles. |
| Review | A written recommendation about the appropriateness of an article for publication; may include suggestions for improvement. |
| Reviewer | A person that examines an article and has the ability to recommend approval of the article for publication or to request that changes be made in the article. |
| Software Requirements Specification | A document that completely describes all of the functions of a proposed system and the constraints under which it must operate. For example, this document. |
| Stakeholder | Any person with an interest in the project who is not a developer. |
| User | Reviewer or Author. |

## 1.4. References

IEEE. _IEEE Std 830-1998 IEEE Recommended Practice for Software Requirements Specifications._ IEEE Computer Society, 1998.

## 1.5. Overview of Document

The next chapter, the Overall Description section, of this document gives an overview of the functionality of the product. It describes the informal requirements and is used to establish a context for the technical requirements specification in the next chapter.

The third chapter, Requirements Specification section, of this document is written primarily for the developers and describes in technical terms the details of the functionality of the product.

Both sections of the document describe the same software product in its entirety, but are intended for different audiences and thus use different language.

# 2.0. Overall Description

## 2 ![](RackMultipart20230125-1-8zjy4d_html_ad0dbebaf9b765da.gif)
 .1 System Environment

**Figure 1 - System Environment**

The Web Publishing System has four active actors and one cooperating system.

The Author, Reader, or Reviewer accesses the Online Journal through the Internet. Any Author or Reviewer communication with the system is through email. The Editor accesses the entire system directly. There is a link to the (existing) Historical Society.

\<\< The division of the Web Publishing System into two component parts, the Online Journal and the Article Manager, is an example of using domain classes to make an explanation clearer. \>\>

## 2.2 Functional Requirements Specification

This section outlines the use cases for each of the active readers separately. The reader, the author and the reviewer have only one use case apiece while the editor is main actor in this system.

### 2.2.1 Reader Use Case

#### Use case: Search Article

**D ![](RackMultipart20230125-1-8zjy4d_html_b907f9fc2c7a97e3.gif)
 iagram:**

**Brief Description**

The Reader accesses the Online Journal Website, searches for an article and downloads it to his/her machine.

**Initial Step-By-Step Description**

Before this use case can be initiated, the Reader has already accessed the Online Journal Website.

1. The Reader chooses to search by author name, category, or keyword.
2. The system displays the choices to the Reader.
3. The Reader selects the article desired.
4. The system presents the abstract of the article to the reader.
5. The Reader chooses to download the article.
6. The system provides the requested article.

**Xref:** Section 3.2.1, Search Article

![](RackMultipart20230125-1-8zjy4d_html_2ebacf39be8a4ead.gif)

**Figure 2 - Article Submission Process**

The _Article_ _Submission Process_ state-transition diagram summarizes the use cases listed below. An Author submits an article for consideration. The Editor enters it into the system and assigns it to and sends it to at least three reviewers. The Reviewers return their comments, which are used by the Editor to make a decision on the article. Either the article is accepted as written, declined, or the Author is asked to make some changes based on the reviews. If it is accepted, possibly after a revision , the Editor sends a copyright form to the Author. When that form is returned, the article is published to the Online Journal. Not shown in the above is the removal of a declined article from the system.

### 2.2.2 Author Use Case

In case of multiple authors, this term refers to the _principal author_, with whom all communication is made.

#### U ![](RackMultipart20230125-1-8zjy4d_html_32f3016131f9f53.gif)
 se case: Submit Article

**Diagram:**

**Brief Description**

The author either submits an original article or resubmits an edited article.

**Initial Step-By-Step Description**

Before this use case can be initiated, the Author has already connected to the Online Journal Website.

1. The Author chooses the _Email Editor_ button.
2. The System uses the _sendto_ HTML tag to bring up the user's email system.
3. The Author fills in the Subject line and attaches the files as directed and emails them.
4. The System generates and sends an email acknowledgement.

**Xref:** Section 3.2.2, Communicate

### 2.2.3 Reviewer Use Case

#### Use case: Submit Review

**Diagram:**

![](RackMultipart20230125-1-8zjy4d_html_e9c22f3ca2c8c1a.gif)

**Brief Description**

The reviewer submits a review of an article.

**Initial Step-By-Step Description**

Before this use case can be initiated, the Reviewer has already connected to the Online Journal Website.

1. The Reviewer chooses the _Email Editor_ button.
2. The System uses the _sendto_ HTML tag to bring up the user's email system.
3. The Reviewer fills in the Subject line and attaches the file as directed and emails it.
4. The System generates and sends an email acknowledgement.

**Xref:** Section 3.2.2, Communicate

### 2.2.4 Editor Use Cases

The Editor has the following sets of use cases:

**F ![](RackMultipart20230125-1-8zjy4d_html_e378972dd1a9c3db.gif)
 igure 3 - Editor Use Cases**

**Update**  **Information use cases**

#### U ![](RackMultipart20230125-1-8zjy4d_html_49b4c9814a31640c.gif)
 se case: Update Author

**Diagram:**

**Brief Description**

The Editor enters a new Author or updates information about a current Author.

**Initial Step-By-Step Description**

Before this use case can be initiated, the Editor has already accessed the main page of the Article Manager.

1. The Editor selects to _Add__/Update_ _Author_.
2. The system presents a choice of adding or updating.
3. The Editor chooses to add or to update.
4. If the Editor is updating an Author, the system presents a list of authors to choose from and presents a grid filling in with the information; else the system presents a blank grid.
5. The Editor fills in the information and submits the form.
6. The system verifies the information and returns the Editor to the Article Manager main page.

**Xref:** Section 3.2.3, Add Author; Section 3.2.5 Update Person

#### Use case: Update Reviewer

**Diagram:**

![](RackMultipart20230125-1-8zjy4d_html_d3d683895208a188.gif)

**Brief Description**

The Editor enters a new Reviewer or updates information about a current Reviewer.

**Initial Step-By-Step Description**

Before this use case can be initiated, the Editor has already accessed the main page of the Article Manager.

1. The Editor selects to _Add__/Update_ _Reviewer_.
2. The system presents a choice of adding or updating.
3. The Editor chooses to add or to update.
4. The system links to the Historical Society Database.
5. If the Editor is updating a Reviewer, the system and presents a grid with the information about the Reviewer; else the system presents list of members for the editor to select a Reviewer and presents a grid for the person selected.
6. The Editor fills in the information and submits the form.
7. The system verifies the information and returns the Editor to the Article Manager main page.

**Xref:** Section 3.2.4, Add Reviewer; Section 3.2.5, Update Person

#### Use case: Update Article

**Diagram:**

![](RackMultipart20230125-1-8zjy4d_html_99ff800538de13ed.gif)

**Brief Description**

The Editor enters information about an existing article.

**Initial Step-By-Step Description**

Before this use case can be initiated, the Editor has already accessed the main page of the Article Manager.

1. The Editor selects to _Update_ _Article_.
2. The system presents s list of active articles.
3. The system presents the information about the chosen article.
4. The Editor updates and submits the form.
5. The system verifies the information and returns the Editor to the Article Manager main page.

**Xref:** Section 3.2.6, Update Article Status

**Handle Article**  **use cases**

#### U ![](RackMultipart20230125-1-8zjy4d_html_19d6454f4c71b2ff.gif)
 se case: Receive Article

**Diagram:**

**Brief Description**

The Editor enters a new or revised article into the system.

**Initial Step-By-Step Description**

Before this use case can be initiated, the Editor has already accessed the main page of the Article Manager and has a file containing the article available.

1. The Editor selects to _Receive Article_.
2. The system presents a choice of entering a new article or updating an existing article.
3. The Editor chooses to add or to update.
4. If the Editor is updating an article, the system presents a list of articles to choose from and presents a grid for filling with the information; else the system presents a blank grid.
5. The Editor fills in the information and submits the form.
6. The system verifies the information and returns the Editor to the Article Manager main page.

**Xref:** Section 3.2.7, Enter Communication

#### Use case: Assign Reviewer

This use case extends the _Update_ _Article_ use case.

**Diagram:**

![](RackMultipart20230125-1-8zjy4d_html_c65ae6f7aebf173c.gif)

**Brief Description**

The Editor assigns one or more reviewers to an article.

**Initial Step-By-Step Description**

Before this use case can be initiated, the Editor has already accessed the article using the _Update_ _Article_ use case.

1. The Editor selects to _Assign Reviewer_.
2. The system presents a list of Reviewers with their status (see data description is section 3.3 below).
3. The Editor selects a Reviewer.
4. The system verifies that the person is still an active member using the Historical Society Database.
5. The Editor repeats steps 3 and 4 until sufficient reviewers are assigned.
6. The system emails the Reviewers, attaching the article and requesting that they do the review.
7. The system returns the Editor to the _Update_ _Article_ use case.

**Xref:** Section 3.2.8, Assign Reviewer

#### U ![](RackMultipart20230125-1-8zjy4d_html_72b125513a5efd05.gif)
 se case: Receive Review

This use case extends the _Update_ _Article_ use case.

**Diagram:**

**Brief Description**

The Editor enters a review into the system.

**Initial Step-By-Step Description**

Before this use case can be initiated, the Editor has already accessed the article using the _Update_ _Article_ use case.

1. The Editor selects to _Receive Review_.
2. The system presents a grid for filling with the information.
3. The Editor fills in the information and submits the form.
4. The system verifies the information and returns the Editor to the Article Manager main page.

**Xref:** Section 3.2.7, Enter Communication

**Check Status**  **use case:**

#### Use case: Check Status

**D ![](RackMultipart20230125-1-8zjy4d_html_e31d7493ae933832.gif)
 iagram:**

**Brief Description**

The Editor checks the status of all active articles.

**Initial Step-By-Step Description**

Before this use case can be initiated, the Editor has already accessed the main page of the Article Manager.

1. The Editor selects to _Check Status_.
2. The system returns a scrollable list of all active articles with their status (see data description in section 3.3 below).
3. The system returns the Editor to the Article Manager main page.

**Xref:** Section 3.2.9, Check Status

**Send Recommendation use cases:**

#### Use case: Send Response

This use case extends the _Update_ _Article_ use case.

**D ![](RackMultipart20230125-1-8zjy4d_html_8d0ea13122d5ce2b.gif)
 iagram:**

**Brief Description**

The Editor sends a response to an Author.

**Initial Step-By-Step Description**

Before this use case can be initiated, the Editor has already accessed the article using the _Update_ _Article_ use case.

1. The Editor selects to _Send Response_.
2. The system calls the email system and puts the Author's email address in the Recipient line and the name of the article on the subject line.
3. The Editor fills out the email text and sends the message.
4. The system returns the Editor to the Article Manager main page.

**Xref:** Section 3.210, Send Communication

#### Use case: Send Copyright

This use case extends the _Update_ _Article_ use case.

**Diagram:**

**B ![](RackMultipart20230125-1-8zjy4d_html_601cec21efa41cca.gif)
 rief Description**

The Editor sends a copyright form to an Author.

**Initial Step-By-Step Description**

Before this use case can be initiated, the Editor has already accessed the article using the _Update_ _Article_ use case.

1. The Editor selects to _Send Copyright_.
2. The system calls the email system and puts the Author's email address in the Recipient line, the name of the article on the subject line, and attaches the copyright form.
3. The Editor fills out the email text and sends the message.
4. The system returns the Editor to the Article Manager main page.

**Xref:** Section 3.2.10, Send Communication

#### Use case: Remove Article

This use case extends the _Update_ _Article_ use case.

![](RackMultipart20230125-1-8zjy4d_html_ff9a83aa80c49bd2.gif)

**Diagram:**

**Brief Description**

The Editor removes an article from the active category.

**Initial Step-By-Step Description**

Before this use case can be initiated, the Editor has already accessed the article using the _Update_ _Article_ use case.

1. The Editor selects to remove an article from the active database.
2. The system provides a list of articles with the status of each.
3. The Editor selects an article for removal.
4. The system removes the article from the active article database and returns the Editor to the Article Manager main page.

**Xref:** Section 3.2.12, Remove Article

**Publish Article**  **use case:**

#### Use case: Publish Article

This use case extends the _Update_ _Article_ use case.

![](RackMultipart20230125-1-8zjy4d_html_beb1ea1a561a9228.gif)

**Diagram:**

**Brief Description**

The Editor transfers an accepted article to the Online Journal.

**Initial Step-By-Step Description**

Before this use case can be initiated, the Editor has already accessed the article using the _Update_ _Article_ use case.

1. The Editor selects to _Publish Article_.
2. The system transfers the article to the Online Journal and updates the search information there.
3. The system removes the article from the active article database and returns the Editor to the Article Manager home page.

**Xref:** Section 3.2.11, Publish Article

\<\< Since three of the actors only have one use case each, the summary diagram only involves the Editor. Adapt the rules to the needs of the document rather than adapt the document to fit the rules. \>\>

## 2.3 User Characteristics

The Reader is expected to be Internet literate and be able to use a search engine. The main screen of the Online Journal Website will have the search function and a link to "Author/Reviewer Information."

The Author and Reviewer are expected to be Internet literate and to be able to use email with attachments.

The Editor is expected to be Windows literate and to be able to use button, pull-down menus, and similar tools.

The detailed look of these pages is discussed in section 3.2 below.

## 2.4 Non-Functional Requirements

The Online Journal will be on a server with high speed Internet capability. The physical machine to be used will be determined by the Historical Society. The software developed here assumes the use of a tool such as Tomcat for connection between the Web pages and the database. The speed of the Reader's connection will depend on the hardware used rather than characteristics of this system.

The Article Manager will run on the editor's PC and will contain an Access database. Access is already installed on this computer and is a Windows operating system.

# 3.0. Requirements Specification

## 3.1 External Interface Requirements

The only link to an external system is the link to the Historical Society (HS) Database to verify the membership of a Reviewer. The Editor believes that a society member is much more likely to be an effective reviewer and has imposed a membership requirement for a Reviewer. The HS Database fields of interest to the Web Publishing Systems are member's name, membership (ID) number, and email address (an optional field for the HS Database).

The _Assign Reviewer_ use case sends the Reviewer ID to the HS Database and a Boolean is returned denoting membership status. The _Update_ _Reviewer_ use case requests a list of member names, membership numbers and (optional) email addresses when adding a new Reviewer. It returns a Boolean for membership status when updating a Reviewer.

## 3.2 Functional Requirements

The Logical Structure of the Data is contained in Section 3.3.1.

### 3.2.1 Search Article

| **Use Case Name** | Search Article |
| --- | --- |
| **XRef** | Section 2.2.1, Search ArticleSDD, Section 7.1 |
| **Trigger** | The Reader assesses the Online Journal Website |
| **Precondition** | The Web is displayed with grids for searching |
| **Basic Path** |
1. The Reader chooses how to search the Web site. The choices are by Author, by Category, and by Keyword.
2. If the search is by Author, the system creates and presents an alphabetical list of all authors in the database. In the case of an article with multiple authors, each is contained in the list.
3. The Reader selects an author.
4. The system creates and presents a list of all articles by that author in the database.
5. The Reader selects an article.
6. The system displays the Abstract for the article.
7. The Reader selects to download the article or to return to the article list or to the previous list.
 |
| **Alternative Paths** | In step 2, if the Reader selects to search by category, the system creates and presents a list of all categories in the database.
1. The Reader selects a category.
2. The system creates and presents a list of all articles in that category in the database. Return to step 5.
In step 2, if the Reader selects to search by keyword, the system presents a dialog box to enter the keyword or phrase.
1. The Reader enters a keyword or phrase.
2. The system searches the Abstracts for all articles with that keyword or phrase and creates and presents a list of all such articles in the database. Return to step 5.
 |
| **Postcondition** | The selected article is downloaded to the client machine. |
| **Exception Paths** | The Reader may abandon the search at any time. |
| **Other** | The categories list is generated from the information provided when article are published and not predefined in the Online Journal database. |

### 3.2.2 Communicate

| **Use Case Name** | Communicate |
| --- | --- |
| **XRef** | Section 2.2.2, Submit Article; Section 2.2.3, Submit ReviewSDD, Section 7.2 |
| **Trigger** | The user selects a _mailto_ link. |
| **Precondition** | The user is on the _Communicate_ page linked from the Online Journal Main Page. |
| **Basic Path** | This use case uses the _mailto_ HTML tag. This invokes the client email facility. |
| **Alternative Paths** | If the user prefers to use his or her own email directly, sufficient information will be contained on the Web page to do so. |
| **Postcondition** | The message is sent. |
| **Exception Paths** | The attempt may be abandoned at any time. |
| **Other** | None |

### 3.2.3 Add Author

| **Use Case Name** | Add Author |
| --- | --- |
| **XRef** | Section 2.2.4, Update AuthorSDD, Section 7.3 |
| **Trigger** | The Editor selects to add a new author to the database. |
| **Precondition** | The Editor has accessed the Article Manager main screen. |
| **Basic Path** |
1. The system presents a blank grid to enter the author information.
2. The Editor enters the information and submits the form.
3. The system checks that the name and email address fields are not blank and updates the database.
 |
| **Alternative Paths** | If in step 2, either field is blank, the Editor is instructed to add an entry. No validation for correctness is made. |
| **Postcondition** | The Author has been added to the database. |
| **Exception Paths** | The Editor may abandon the operation at any time. |
| **Other** | The author information includes the name mailing address and email address. |

### 3.2.4 Add Reviewer

| **Use Case Name** | Add Reviewer |
| --- | --- |
| **XRef** | Section 2.2.4, Update ReviewerSDD, Section 7.4 |
| **Trigger** | The Editor selects to add a new reviewer to the database. |
| **Precondition** | The Editor has accessed the Article Manager main screen. |
| **Basic Path** |
1. The system accesses the Historical Society (HS) database and presents an alphabetical list of the society members.
2. The Editor selects a person.
3. The system transfers the member information from the HS database to the Article Manager (AM) database. If there is no email address in the HS database, the editor is prompted for an entry in that field.
4. The information is entered into the AM database.
 |
| **Alternative Paths** | In step 3, if there is no entry for the email address in the HS database or on this grid, the Editor will be reprompted for an entry. No validation for correctness is made. |
| **Postcondition** | The Reviewer has been added to the database. |
| **Exception Paths** | The Editor may abandon the operation at any time. |
| **Other** | The Reviewer information includes name, membership number, mailing address, categories of interest, and email address. |

### 3.2.5 Update Person

| **Use Case Name** | Update Person |
| --- | --- |
| **XRef** | Sec 2.2.4 Update Author; Sec 2.2.4 Update ReviewerSDD, Section 7.5 |
| **Trigger** | The Editor selects to update an author or reviewer and the person is already in the database. |
| **Precondition** | The Editor has accessed the Article Manager main screen. |
| **Basic Path** |
1. The Editor selects Author or Reviewer.
2. The system creates and presents an alphabetical list of people in the category.
3. The Editor selects a person to update.
4. The system presents the database information in grid form for modification.
5. The Editor updates the information and submits the form.
6. The system checks that required fields are not blank.
 |
| **Alternative Paths** | In step 5, if any required field is blank, the Editor is instructed to add an entry. No validation for correctness is made. |
| **Postcondition** | The database has been updated. |
| **Exception Paths** | If the person is not already in the database, the use case is abandoned. In addition, the Editor may abandon the operation at any time. |
| **Other** | This use case is not used when one of the other use cases is more appropriate, such as to add an article or a reviewer for an article. |

### 3.2.6 Update Article Status

| **Use Case Name** | Update Article Status |
| --- | --- |
| **XRef** | Section 2.2.4, Update ArticleSDD, Section 7.6 |
| **Trigger** | The Editor selects to update the status of an article in the database. |
| **Precondition** | The Editor has accessed the Article Manager main screen and the article is already in the database. |
| **Basic Path** |
1. The system creates and presents an alphabetical list of all active articles.
2. The Editor selects the article to update.
3. The system presents the information about the article in grid format.
4. The Editor updates the information and resubmits the form.
 |
| **Alternative Paths** | In step 4, the use case _Enter Communication_ may be invoked. |
| **Postcondition** | The database has been updated. |
| **Exception Paths** | If the article is not already in the database, the use case is abandoned. In addition, the Editor may abandon the operation at any time. |
| **Other** | This use case can be used to add categories for an article, to correct typographical errors, or to remove a reviewer who has missed a deadline for returning a review. It may also be used to allow access to the named use case to enter an updated article or a review for an article. |

### 3.2.7 Enter Communication

| **Use Case Name** | Enter Communication |
| --- | --- |
| **XRef** | Section 2.2.4, Receive Article; Section 2.2.4, Receive ReviewSDD, Section 7.7 |
| **Trigger** | The Editor selects to add a document to the system. |
| **Precondition** | The Editor has accessed the Article Manager main screen and has the file of the item to be entered available. |
| **Basic Path** |
1. The Editor selects the article using the _3.2.6, Update_ _Article Status_ use case.
2. The Editor attaches the file to the grid presented and updates the respective information about the article.
3. When the Editor updates the article status to indicate that a review is returned, the respective entry in the Reviewer table is updated.
 |
| **Alternative Paths** | None |
| **Postcondition** | The article entry is updated in the database. |
| **Exception Paths** | The Editor may abandon the operation at any time. |
| **Other** | This use case extends _3.2.6, Update_ _Article_ _Status_ |

### 3.2.8 Assign Reviewer

| **Use Case Name** | Assign Reviewer |
| --- | --- |
| **XRef** | Section 2.2.4, Assign ReviewerSDD, Section 7.8 |
| **Trigger** | The Editor selects to assign a reviewer to an article. |
| **Precondition** | The Editor has accessed the Article Manager main screen and the article is already in the database. . |
| **Basic Path** |
1. The Editor selects the article using the _3.2.6, Update_ _Article Status_ use case.
2. The system presents an alphabetical list of reviewers with their information.
3. The Editor selects a reviewer for the article.
4. The system updates the article database entry and emails the reviewer with the standard message and attaches the text of the article without author information.
5. The Editor has the option of repeating this use case from step 2.
 |
| **Alternative Paths** | None. |
| **Postcondition** | At least one reviewer has been added to the article information and the appropriate communication has been sent. |
| **Exception Paths** | The Editor may abandon the operation at any time. |
| **Other** | This use case extends _3.2.6, Update_ _Article_ _Status._ The Editor, prior to implementation of this use case, will provide the message text. |

### 3.2.9 Check Status

| **Use Case Name** | Check Status |
| --- | --- |
| **XRef** | Section 2.2.4, Check StatusSDD, Section 7.9 |
| **Trigger** | The Editor has selected to check status of all active articles. |
| **Precondition** | The Editor has accessed the Article Manager main screen. |
| **Basic Path** |
1. The system creates and presents a list of all active articles organized by their status.
2. The Editor may request to see the full information about an article.
 |
| **Alternative Paths** | None. |
| **Postcondition** | The requested information has been displayed. |
| **Exception Paths** | The Editor may abandon the operation at any time. |
| **Other** | The editor may provide an enhanced list of status later. At present, the following categories must be provided:
1. Received but no further action taken
2. Reviewers have been assigned but not all reviews are returned (include dates that reviewers were assigned and order by this criterion).
3. Reviews returned but no further action taken.
4. Recommendations for revision sent to Author but no response as of yet.
5. Author has revised article but no action has been taken.
6. Article has been accepted and copyright form has been sent.
7. Copyright form has been returned but article is not yet published.
A published article is automatically removed from the active article list. |

### 3.2.10 Send Communication

| **Use Case Name** | Send Communication |
| --- | --- |
| **XRef** | Section 2.2.4, Send Response; Section 2.2.4, Send CopyrightSDD, Section 7.10 |
| **Trigger** | The editor selects to send a communication to an author. |
| **Precondition** | The Editor has accessed the Article Manager main screen. |
| **Basic Path** |
1. The system presents an alphabetical list of authors.
2. The Editor selects an author.
3. The system invokes the Editor's email system entering the author's email address into the _To:_ entry.
4. The Editor uses the email facility.
 |
| **Alternative Paths** | None. |
| **Postcondition** | The communication has been sent. |
| **Exception Paths** | The Editor may abandon the operation at any time. |
| **Other** | The standard copyright form will be available in the Editor's directory for attaching to the email message, if desired. |

### 3.2.11 Publish Article

| **Use Case Name** | Publish Article |
| --- | --- |
| **XRef** | Section 2.2.4, Publish ArticleSDD, Section 7.11 |
| **Trigger** | The Editor selects to transfer an approved article to the Online Journal. |
| **Precondition** | The Editor has accessed the Article Manager main screen. |
| **Basic Path** |
1. The system creates and presents an alphabetical list of the active articles that are flagged as having their copyright form returned.
2. The Editor selects an article to publish.
3. The system accesses the Online Database and transfers the article and its accompanying information to the Online Journal database.
4. The article is removed from the active article database.
 |
| **Alternative Paths** | None. |
| **Postcondition** | The article is properly transferred. |
| **Exception Paths** | The Editor may abandon the operation at any time. |
| **Other** | Find out from the Editor to see if the article information should be archived somewhere. |

### 3.2.12 Remove Article

| **Use Case Name** | Remove Article |
| --- | --- |
| **XRef** | Section 2.2.4, Remove ArticleSDD, Section 7.12 |
| **Trigger** | The Editor selects to remove an article from the active article database. |
| **Precondition** | The Editor has accessed the Article Manager main screen. |
| **Basic Path** |
1. The system provides an alphabetized list of all active articles.
2. The editor selects an article.
3. The system displays the information about the article and requires that the Editor confirm the deletion.
4. The Editor confirms the deletion.
 |
| **Alternative Paths** | None. |
| **Postcondition** | The article is removed from the database. |
| **Exception Paths** | The Editor may abandon the operation at any time. |
| **Other** | Find out from the Editor to see if the article and its information information should be archived somewhere. |

## 3.3 Detailed Non-Functional Requirements

### 3.3.1 Logical Structure of the Data

The logical structure of the data to be stored in the internal Article Manager database is given below.

![](RackMultipart20230125-1-8zjy4d_html_47b7fd67cf399e65.gif)

**Figure 4 - Logical Structure of the Article Manager Data**

The data descriptions of each of these data entities is as follows:

**Author**  **Data Entity**

| **Data Item** | **Type** | **Description** | **Comment** |
| --- | --- | --- | --- |
| Name | Text | Name of principle author |
 |
| Email Address | Text | Internet address |
 |
| Article | Pointer | Article entity | May be several |

**Reviewer**  **Data Entity**

| **Data Item** | **Type** | **Description** | **Comment** |
| --- | --- | --- | --- |
| Name | Text | Name of principle author |
 |
| ID | Integer | ID number of Historical Society member | Used as key in Historical Society Database |
| Email Address | Text | Internet address |
 |
| Article | Pointer | Article entity of | May be several |
| Num Review | Integer | Review entity | Number of not returned reviews |
| History | Text | Comments on past performance |
 |
| Specialty | Category | Area of expertise | May be several |

**Review**  **Data Entity**

| **Data Item** | **Type** | **Description** | **Comment** |
| --- | --- | --- | --- |
| Article | Pointer | Article entity |
 |
| Reviewer | Pointer | Reviewer entity | Single reviewer |
| Date Sent | Date | Date sent to reviewer |
 |
| Returned | Date | Date returned; null if not returned |
 |
| Contents | Text | Text of review |
 |

**Article**  **Data Entity**

| **Data Item** | **Type** | **Description** | **Comment** |
| --- | --- | --- | --- |
| Name | Text | Name of Article |
 |
| Author | Pointer | Author entity | Name of principle author |
| Other Authors | Text | Other authors is any; else null | Not a pointer to an Author entity |
| Reviewer | Pointer | Reviewer entity | Will be several |
| Review | Pointer | Review entity | Set up when reviewer is set up |
| Contents | Text | Body of article | Contains Abstract as first paragraph. |
| Category | Text | Area of content | May be several |
| Accepted | Boolean | Article has been accepted for publication | Needs Copyright form returned |
| Copyright | Boolean | Copyright form has been returned | Not relevant unless Accepted is True. |
| Published | Boolean | Sent to Online Journal | Not relevant unless Accepted is True. Article is no longer active and does not appear in status checks. |

The Logical Structure of the data to be stored in the Online Journal database on the server is as follows:

**Published Article**  **Entity**

| **Data Item** | **Type** | **Description** | **Comment** |
| --- | --- | --- | --- |
| Name | Text | Name of Article |
 |
| Author | Text | Name of one Author | May be several |
| Abstract | Text | Abstract of article | Used for keyword search |
| Content | Text | Body of article |
 |
| Category | Text | Area of content | May be several |

### 3.3.2 Security

The server on which the Online Journal resides will have its own security to prevent unauthorized _write_/_delete_ access. There is no restriction on _read_ access. The use of email by an Author or Reviewer is on the client systems and thus is external to the system.

The PC on which the Article Manager resides will have its own security. Only the Editor will have physical access to the machine and the program on it. There is no special protection built into this system other than to provide the editor with _write_ access to the Online Journal to publish an article.

# Index

Abstract, 6, 17, 27

add, 9, 11, 19, 20, 21

Add, 8, 9, 19

Article, 1, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28

Article Manager, 5, 8, 9, 10, 11, 12, 13, 14, 15, 16, 19, 20, 21, 22, 23, 24, 25, 28

Author, 1, 4, 5, 6, 7, 8, 9, 13, 14, 16, 17, 19, 20, 22, 23, 25, 26, 27

Category, 5, 14, 17, 18, 20, 21, 23, 26, 27

Database, 2, 9, 11, 14, 15, 16, 17, 18, 19, 20, 21, 22, 24, 25, 26, 27

Editor, 1, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 19, 20, 21, 22, 23, 24, 25, 28

Field, 17, 19, 20

Form, 1, 6, 9, 10, 11, 12, 14, 19, 20, 21, 23, 24, 27

Grid, 9, 11, 12, 19, 20, 21

Historical Society, 1, 5, 9, 11, 16, 17, 19, 20, 26

Online Journal, 4, 5, 6, 7, 15, 16, 17, 18, 24, 27, 28

Reader, 4, 5, 6, 16, 17, 18

Review, 1, 7, 11, 12, 18, 21, 23, 26, 27

Reviewer, 1, 4, 5, 6, 7, 9, 11, 16, 17, 19, 20, 21, 22, 23, 26, 27

Security, 27, 28

Status, 11, 12, 13, 14, 17, 21, 22, 23, 27

update, 9, 11, 20, 21

Update, 8, 9, 10, 11, 12, 13, 14, 15, 17, 19, 20, 21, 22

User, 7, 16, 18

Web Publishing System, 1, 4, 5, 17