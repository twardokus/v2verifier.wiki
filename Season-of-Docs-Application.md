# Enhance V2Verifier User and Contributor Guides

## About Us

V2Verifier (current version 1.1, first released in April 2020) is an MIT-licensed project for developing an affordable testbed for vehicle-to-vehicle (V2V) communications security, in which vehicles are expected to securely talk with one another over the air to coordinate their movements. Specifically, this project develops the software component of a software-defined radio (SDR) testbed, where each SDR represents or emulates a vehicle, and features the first open-source implementation of IEEE 1609.2 security standard along with IEEE 1609.3 (Wireless Access in Vehicular Environments - WAVE) protocol stack. Widespread use of V2V promises prevention of up to 600,000 collisions, 270,000 injuries, and thousands of deaths annually in the U.S. However, the lack of accessible and affordable testbeds for evaluating V2V security protocols in realistic wireless environments (not to mention on actual roads) remains an obstacle to rigorous security assessment and large-scale V2V deployment. In fact, even commercial evaluation kits have only recently begun to implement V2V security protocols, and no open-source implementations are known to be available. We fill this gap by developing an entirely open-source and affordable testbed -- V2Verifier. It initially came to existence through limited funding support from the National Security Agency (NSA) for capacity building and has been growing since then.

Our initial contributors have been the students/instructors and researchers in Rochester Institute of Technology (RIT), but our network of contributors has recently grown after interested researchers from Canada identified and subsequently joined V2Verifier project and in combination with [Open@RIT](https://www.rit.edu/research/open) we are developing additional community resources over 2021. This testbed has been already used for teaching purposes in RIT, and is also used to successfully detect at least one vulnerability in V2V communications with regard to trustworthiness of the V2V messages ([published](http://rahbari.csec.rit.edu/papers/V2Verifier_ICC21.pdf) in IEEE ICC’21 conference and then [secured a demo slot](http://rahbari.csec.rit.edu/papers/V2Verifier_Demo_CNERT2021.pdf) in INFOCOM’21 Workshops). It is critical to authenticate incoming V2V messages; otherwise, a decisive action (e.g., swerving) might be taken based on a forged message, leading to a collision or another unsafe outcome. As we aim at developing an affordable testbed, the potential contributors are researchers who do not have access to expensive V2V roads and equipment but would like to test and verify their solutions. Likewise, the automakers who want to test their new designs first before deploying them on their vehicles would be potential future contributors (or users). The testbed can be used for teaching and training purposes too and instructors and students will be its future users. A high-quality contributor and user guide can help expand the users of this testbed, for both research and education. After all, V2V technology cannot be considered safe or reliable enough to unleash its benefits on roadways until significant safety concerns have been addressed.

## Our project

### Problem

We currently have limited, basic documentation for V2Verifier, that includes basic instructions on how to install the testbed and how to run a simple example. However, different types of potential collaborators and users, namely, researchers, instructors, students, and auto makers, will want user guides and documentation customized for their needs and objectives. They need clear and complete installation instructions with hints on how to fix possible issues, a description of the testbed architecture and its dependencies, and instructions on how to contribute for their particular use cases.  Unfortunately, we currently do not have technical writers in our team, or funding to bring such writers onboard, to first expand the documentation and then customize it as per different types of potential users and contributors. As this is our first documentation project, we are going to leverage Open@RIT to help plan and develop a more comprehensive strategy for our documentation but lack technical writers to help execute and complete it.. The process also assumes that contributors are already familiar with GitHub, although many of our users are not professional developers.

### Scope

The V2Verifier documentation project will:
* Audit the existing documentation, identify the gaps in it, and create documentation for the main target users or contributor types.
* Create contributing guidelines to help contributors new to GitHub to help them be able to use our testbed or contribute to it.
* Incorporate feedback from testbed users (instructors, students, and researchers) and the wider V2V security community.
* Work with the release team to update the documentation on the V2Verifier site (to be launched), and to create a process for keeping the documentation in sync with the update testbed going forward.

Work that is out-of-scope for this project:
* This project will not create any GitHub tutorials; instead, the cheat sheet will link to existing material that is relevant and helpful.
* This project will not expect any coding for the V2Verifier testbed itself.

We currently do not have a strong technical writing candidate for this project, and we estimate that this work will take four months to complete. The V2Verifier faculty advisor has committed to supporting the project along with some support by Open@RIT as well.

### Measuring your project’s success

We believe that this improved documentation will result in more pull and push requests from new contributors and users. We will track two metrics (number of push requests and number of pull requests from new contributors) monthly after the documentation is published. We will also track the number of contributors who have made more than two contributions overall and the number of mentions/citations in research or white papers, starting semi-annually after the documentation is published.

We are working with Open@RIT who will be leveraging [Grimoire Lab](https://chaoss.github.io/grimoirelab/) to collect and analyze the following metrics.

We would consider the project successful if,  a year after publication of the new documentation:
* The number of pull requests increases by 30%
* The number of new contributors increases by 50% per each category (researchers and instructors/students)
* The number of contributors who have made >2 contributions increases by 10%
* The number of citations in every semi-annual period increases by 1 

## Project budget

| Budget item                                                          | Amount  | Running Total | Notes/justifications                                                        |
|----------------------------------------------------------------------|---------|---------------|-----------------------------------------------------------------------------|
| Technical writer audit, update, test, and publish new documentation  | 6200.00 | 6200.00       |                                                                             |
| Logo and template design                                             | 200.00  | 6400.00       | Design work to create branding, logos, templates for the documentation site |
| Design and launch a website (hosted by RIT)                                     | 800.00  | 7200.00       |                                                                             |
| Volunteer stipends                                                   | 500.00  | 7700.00       | 1 stipend for a volunteer who is able to provide technical support and mentorship on the implementation of V2Verifier.                                                         |
| Project t-shirts (6 t-shirts)                                        | 150.00  | 7850.00       |                                                                             |
| V2Verifier laptop stickers/decal magnets (20)                        | 200     | 8050.00       |                                                                             |
|                                                                      |         |               |                                                                             |
| TOTAL                                                                |         | 8050.00       |                                                                             |

## Additional information

We have not worked with technical writers before and have not developed documentation either (other than basic README files and simple installation guides). Having said that, Open@RIT employs several experienced writers as well as open source community consultants which can help mentor the technical writer in areas that are not related to the technical aspects of V2Verifier. 

We have not taken part in Google Summer of Code or a similar program. However, Open@RIT had students ([here](https://github.com/FOSSRIT/Open-Video-chat)) in the past who took part in [Google Summer of Code](https://g.co/gsoc). We are going to collaborate with combination with Open@RIT over the summer to develop additional community resources over 2021.

### Contact info
Technical writers interested in working on this project should send an email to [rahbari@mail.rit.edu](mailto:rahbari@mail.rit.edu) or open an issue. Please include links to your technical writing work or portfolio/resumé/CV.