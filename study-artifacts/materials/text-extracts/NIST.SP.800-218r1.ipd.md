# Extracted text: NIST.SP.800-218r1.ipd.pdf

Source: Materials/NIST.SP.800-218r1.ipd.pdf

## Page 1

NIST Special Publication 800 
NIST SP 800-218r1 ipd
Secure Software Development 
Framework (SSDF) Version 1.2 
Recommendations for Mitigating the Risk of Software 
Vulnerabilities 
Initial Public Draft 
Harold Booth 
Michael Ogata 
Murugiah Souppaya 
Karen Kent 
Donna Dodson 
This publication is available free of charge from: 
https://doi.org/10.6028/NIST.SP.800-218r1.ipd 


## Page 2

 
NIST Special Publication 800  
NIST SP 800-218r1 ipd 
Secure Software Development 
Framework (SSDF) Version 1.2 
Recommendations for Mitigating the Risk of Software 
Vulnerabilities 
Initial Public Draft 
Harold Booth 
Computer Security Division 
Information Technology Laboratory  
 
Michael Ogata 
Applied Cybersecurity Division 
Information Technology Laboratory 
 
 
 
Karen Kent  
Trusted Cyber Annex 
Murugiah Souppaya* 
Donna Dodson* 
*Former NIST employee; all work for this 
publication was done while at NIST. 
This publication is available free of charge from:  
https://doi.org/10.6028/NIST.SP.800-218r1.ipd 
December 2025 
 
U.S. Department of Commerce  
Howard Lutnick, Secretary of Commerce 
National Institute of Standards and Technology  
Craig Burkhardt, Acting Under Secretary of Commerce for Standards and Technology and Acting NIST Director  
 


## Page 3

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
Certain equipment, instruments, software, or materials, commercial or non-commercial, are identified in this 
paper in order to specify the experimental procedure adequately. Such identification does not imply 
recommendation or endorsement of any product or service by NIST, nor does it imply that the materials or 
equipment identified are necessarily the best available for the purpose.  
There may be references in this publication to other publications currently under development by NIST in 
accordance with its assigned statutory responsibilities. The information in this publication, including concepts and 
methodologies, may be used by federal agencies even before the completion of such companion publications. 
Thus, until each publication is completed, current requirements, guidelines, and procedures, where they exist, 
remain operative. For planning and transition purposes, federal agencies may wish to closely follow the 
development of these new publications by NIST.   
Organizations are encouraged to review all draft publications during public comment periods and provide feedback 
to NIST. Many NIST cybersecurity publications, other than the ones noted above, are available at 
https://csrc.nist.gov/publications. 
Authority 
This publication has been developed by NIST in accordance with its statutory responsibilities under the Federal 
Information Security Modernization Act (FISMA) of 2014, 44 U.S.C. § 3551 et seq., Public Law (P.L.) 113-283. NIST is 
responsible for developing information security standards and guidelines, including minimum requirements for 
federal information systems, but such standards and guidelines shall not apply to national security systems 
without the express approval of appropriate federal officials exercising policy authority over such systems. This 
guideline is consistent with the requirements of the Office of Management and Budget (OMB) Circular A-130. 
 
Nothing in this publication should be taken to contradict the standards and guidelines made mandatory and 
binding on federal agencies by the Secretary of Commerce under statutory authority. Nor should these guidelines 
be interpreted as altering or superseding the existing authorities of the Secretary of Commerce, Director of the 
OMB, or any other federal official.  This publication may be used by nongovernmental organizations on a voluntary 
basis and is not subject to copyright in the United States. Attribution would, however, be appreciated by NIST.  
NIST Technical Series Policies 
Copyright, Use, and Licensing Statements 
NIST Technical Series Publication Identifier Syntax 
How to Cite this NIST Technical Series Publication 
Booth H, Ogata M, Souppaya M, Kent K, Dodson D (2025) Secure Software Development Framework (SSDF) Version 
1.2: Recommendations for Mitigating the Risk of Software Vulnerabilities. (National Institute of Standards and 
Technology, Gaithersburg, MD), NIST Special Publication (SP) NIST SP 800-218r1 ipd. 
https://doi.org/10.6028/NIST.SP.800-218r1.ipd   
Author ORCID iDs 
Harold Booth: 0000-0003-0373-6219 
Michael Ogata: 0000-0002-8457-2430 
Murugiah Souppaya: 0000-0002-8055-8527 
Karen Kent: 0000-0001-6334-9486 


## Page 4

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
Public Comment Period 
December 17, 2025 – January 30, 2026 
Submit Comments  
ssdf@nist.gov 
  
National Institute of Standards and Technology 
Attn: Computer Security Division, Information Technology Laboratory 
100 Bureau Drive (Mail Stop 8930) Gaithersburg, MD 20899-8930 
Additional Information 
Additional information about this publication is available at https://csrc.nist.gov/pubs/sp/800/218/r1/ipd,  
including related content, potential updates, and document history.  
All comments are subject to release under the Freedom of Information Act (FOIA). 


## Page 5

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
i 
1 
2 
3 
4 
5 
6 
7 
8 
9 
10 
11 
12 
13 
14 
15 
16 
17 
18 
19 
20 
21 
22 
23 
24 
25 
26 
27 
28 
Abstract 
Few software development life cycle (SDLC) models explicitly address software security in 
detail, so secure software development practices usually need to be added to each SDLC model 
to ensure that the software being developed is well-secured. This document recommends the 
Secure Software Development Framework (SSDF) — a core set of high-level secure software 
development practices that can be integrated into each SDLC implementation. Following such 
practices should help software producers reduce the number of vulnerabilities in released 
software, reduce the potential impact of the exploitation of undetected or unaddressed 
vulnerabilities, and address the root causes of vulnerabilities to prevent future recurrences. 
Because the framework provides a common vocabulary for secure software development, 
software acquirers can also use it to foster communications with suppliers in acquisition 
processes and other management activities. 
Keywords 
secure software development; Secure Software Development Framework (SSDF); secure 
software development practices; software acquisition; software development; software 
development life cycle (SDLC); software security.  
Reports on Computer Systems Technology 
The Information Technology Laboratory (ITL) at the National Institute of Standards and 
Technology (NIST) promotes the U.S. economy and public welfare by providing technical 
leadership for the Nation’s measurement and standards infrastructure. ITL develops tests, test 
methods, reference data, proof of concept implementations, and technical analyses to advance 
the development and productive use of information technology. ITL’s responsibilities include 
the development of management, administrative, technical, and physical standards and 
guidelines for the cost-effective security and privacy of other than national security-related 
information in federal information systems. The Special Publication 800-series reports on ITL’s 
research, guidelines, and outreach efforts in information system security, and its collaborative 
activities with industry, government, and academic organizations. 
 
 


## Page 6

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
ii 
29 
30 
31 
32 
33 
34 
35 
36 
37 
38 
39 
40 
41 
42 
43 
44 
45 
46 
47 
48 
49 
50 
51 
52 
53 
54 
55 
56 
57 
58 
59 
60 
61 
62 
63 
64 
Audience 
There are two primary audiences for this document. The first is software producers (e.g., 
commercial-off-the-shelf [COTS] product vendors, government-off-the-shelf [GOTS] software 
developers, custom software developers, internal development teams), regardless of size, 
sector, or level of maturity. The second is software acquirers — both federal agencies and other 
organizations. Readers of this document are not expected to be experts in secure software 
development in order to understand it, but such expertise is required to implement its 
recommended practices. 
Personnel within the following Workforce Categories and Specialty Areas from the National 
Initiative for Cybersecurity Education (NICE) Cybersecurity Workforce Framework [SP800181] 
are most likely to find this publication of interest: 
• Securely Provision (SP): Risk Management (RSK), Software Development (DEV), Systems 
Requirements Planning (SRP), Test and Evaluation (TST), Systems Development (SYS) 
• Operate and Maintain (OM): Systems Analysis (ANA) 
• Oversee and Govern (OV): Training, Education, and Awareness (TEA); Cybersecurity 
Management (MGT); Executive Cyber Leadership (EXL); Program/Project Management 
(PMA) and Acquisition 
• Protect and Defend (PR): Incident Response (CIR), Vulnerability Assessment and 
Management (VAM) 
• Analyze (AN): Threat Analysis (TWA), Exploitation Analysis (EXP) 
Note to Reviewers 
Reviewers are encouraged to provide feedback on the SSDF at any time, especially while 
implementing it into organizational and software development efforts. Input from a variety of 
software producers will inform the future refinement and periodic revision of the SSDF.  
If you are from a standards-developing organization or another organization that has produced 
a set of secure practices and you would like to map your secure software development 
standard or guidance to the SSDF, please contact the authors at ssdf@nist.gov. Additionally, 
you can use the National Online Informative References Program (OLIR) to submit mappings 
that augment the existing set of informative references. 
This preliminary revision to the SSDF is in response to Executive Order 14306 [EO14306], which 
calls for updating “practices, procedures, controls, and implementation examples regarding the 
secure and reliable development and delivery of software as well as the security of the 
software itself.” Changes and additions to the examples for several practices were made to 
address potential areas of concern.  
The authors also request specific feedback on the following:  
• Are there any additional examples that would further the goal of this update? 


## Page 7

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
iii 
65 
66 
67 
68 
69 
70 
71 
72 
73 
• Are there other necessary modifications “regarding the secure and reliable development 
and delivery of software as well as the security of the software itself”? 
• Two new practices have been added in this update: PO.6 to address the need for 
improvement over time and PS.4 to address the need for robust and reliable updates.  
o Are more tasks needed for these two practices? 
o Are the tasks that are currently there the right ones? 
o What additional examples would you like to see for these practices/tasks? 
o What additional references are useful to support these practices/tasks? 
 
 


## Page 8

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
iv 
74 
75 
76 
77 
78 
79 
80 
81 
82 
83 
84 
85 
86 
87 
88 
89 
90 
91 
92 
93 
94 
95 
96 
97 
98 
99 
100 
101 
Call for Patent Claims 
This public review includes a call for information on essential patent claims (claims whose use 
would be required for compliance with the guidance or requirements in this Information 
Technology Laboratory (ITL) draft publication). Such guidance and/or requirements may be 
directly stated in this ITL Publication or by reference to another publication. This call also 
includes disclosure, where known, of the existence of pending U.S. or foreign patent 
applications relating to this ITL draft publication and of any relevant unexpired U.S. or foreign 
patents. 
ITL may require from the patent holder, or a party authorized to make assurances on its behalf, 
in written or electronic form, either: 
a) assurance in the form of a general disclaimer to the effect that such party does not hold 
and does not currently intend holding any essential patent claim(s); or 
b) assurance that a license to such essential patent claim(s) will be made available to 
applicants desiring to utilize the license for the purpose of complying with the guidance 
or requirements in this ITL draft publication either: 
i. 
under reasonable terms and conditions that are demonstrably free of any unfair 
discrimination; or 
ii. 
without compensation and under reasonable terms and conditions that are 
demonstrably free of any unfair discrimination. 
Such assurance shall indicate that the patent holder (or third party authorized to make 
assurances on its behalf) will include in any documents transferring ownership of patents 
subject to the assurance, provisions sufficient to ensure that the commitments in the assurance 
are binding on the transferee, and that the transferee will similarly include appropriate 
provisions in the event of future transfers with the goal of binding each successor-in-interest. 
The assurance shall also indicate that it is intended to be binding on successors-in-interest 
regardless of whether such provisions are included in the relevant transfer documents. 
Such statements should be addressed to: ssdf@nist.gov  
 
 


## Page 9

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
v 
102 
103 
104 
105 
106 
107 
108 
109 
110 
111 
Table of Contents 
Executive Summary ............................................................................................................................1 
1. Introduction ...................................................................................................................................2 
2. Secure Software Development Framework .....................................................................................5 
References ....................................................................................................................................... 39 
Appendix A. List of Symbols, Abbreviations, and Acronyms ............................................................... 43 
Appendix B. Change Log ................................................................................................................... 46 
List of Tables 
Table 1. Secure Software Development Framework (SSDF) Version 1.2................................................7 
 
 


## Page 10

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
vi 
112 
113 
114 
115 
116 
117 
118 
119 
120 
121 
122 
123 
124 
125 
126 
127 
128 
129 
130 
131 
132 
133 
134 
135 
136 
137 
138 
139 
140 
141 
142 
143 
144 
145 
146 
147 
Acknowledgments 
For this release (December 2025): 
The authors thank all of the organizations and individuals who provided initial comments for 
this draft. 
The authors would like to acknowledge the contributions of Jeremy Licata and Laura Calloway 
of NIST for providing updated mappings to SP 800-53 and SP 800-161r1, respectively. The 
authors would also like to thank Jon Boyens, Vicky Pillitteri, Andy Regenscheid, Jim Foti, and 
Isabel Van Wyk of NIST for their support during the development of this revision. 
The authors of this revision — Harold Booth, Michael Ogata, and Karen Kent — are responsible 
for the changes identified in the change log (Appendix C) of this document. 
For the initial release (February 2022): 
The authors thank all of the organizations and individuals who provided input for this update to 
the SSDF. NIST held a June 2021 workshop and received over 150 position papers, many of 
which suggested secure software development practices, tasks, examples of implementations, 
and references for consideration for this SSDF update. The authors appreciate all of those 
suggestions, as well as the input from those who spoke at or attended the workshop and 
shared their thoughts during or after the workshop. 
Additionally, the authors appreciate the public comments submitted by dozens of organizations 
and individuals and wish to acknowledge the particularly helpful feedback from Amazon Web 
Services, Apiiro, Blackberry, BSA | The Software Alliance, the Enterprise Cloud Coalition, the 
General Services Administration (GSA), Google, IBM, Medical Imaging & Technology Alliance 
(MITA), Microsoft, Oracle, the Software Assurance Forum for Excellence in Code (SAFECode), 
Synopsys, the U.S. Navy, Xoomworks, and Robert Grupe. Representatives of Siemens Energy 
and Synopsis contributed mappings to new references. 
The authors thank all of their NIST colleagues for their support throughout the SSDF update, 
especially Curt Barker, Paul Black, Jon Boyens, Jim Foti, Barbara Guttman, Mat Heyman, Nicole 
Keller, Matt Scholl, Adam Sedgewick, Kevin Stine, and Isabel Van Wyk. 
The authors also wish to thank all of the individuals and organizations who provided comments 
on drafts of the original version of the SSDF, including the Administrative Offices of the U.S. 
Courts, The Aerospace Corporation, BSA | The Software Alliance, Capitis Solutions, the 
Consortium for Information & Software Quality (CISQ), HackerOne, Honeycomb Secure 
Systems, iNovex, Ishpi Information Technologies, the Information Security and Privacy Advisory 
Board (ISPAB), Juniper Networks, Microsoft, MITA, Naval Sea Systems Command (NAVSEA), 
NIST, Northrop Grumman, the Office of the Undersecretary of Defense for Research and 
Engineering, Red Hat, SAFECode, and the Software Engineering Institute (SEI). 
 


## Page 11

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
1 
148 
149 
150 
151 
152 
153 
154 
155 
156 
157 
158 
159 
160 
161 
162 
163 
164 
165 
166 
167 
168 
169 
170 
171 
172 
173 
174 
Executive Summary 
This document describes a set of fundamental, sound practices for secure software 
development called the Secure Software Development Framework (SSDF). Organizations should 
integrate the SSDF throughout their existing software development practices, express their 
secure software development requirements to third-party suppliers using SSDF conventions, 
and acquire software that meets the practices described in the SSDF. Using the SSDF helps 
organizations to meet the following secure software development recommendations:  
• Organizations should ensure that their people, processes, and technology are prepared 
to perform secure software development.  
• Organizations should protect all components of their software from tampering and 
unauthorized access.  
• Organizations should produce well-secured software with minimal security 
vulnerabilities in its releases.  
• Organizations should identify residual vulnerabilities in their software releases and 
respond appropriately to address those vulnerabilities and prevent similar ones from 
occurring in the future.  
The SSDF does not prescribe how to implement each practice. The focus is on the outcomes of 
the practices rather than on the tools, techniques, and mechanisms to do so. This means that 
the SSDF can be used by organizations in any sector or community, regardless of size or 
cybersecurity sophistication. It can also be used for any type of software development, 
regardless of technology, platform, programming language, or operating environment.  
The SSDF defines only a high-level subset of what organizations may need to do, so 
organizations should consult the references and other resources for additional information on 
implementing the practices. Not all practices are applicable to all use cases; organizations 
should adopt a risk-based approach to determine what practices are relevant, appropriate, and 
effective to mitigate the threats to their software development practices. 
 


## Page 12

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
2 
175 
176 
177 
178 
179 
180 
181 
182 
183 
184 
185 
186 
187 
188 
189 
190 
191 
192 
193 
194 
195 
196 
197 
198 
199 
200 
201 
202 
203 
204 
205 
206 
207 
208 
209 
210 
211 
1. Introduction  
A software development life cycle (SDLC)1
1 The acronym “SDLC” is also widely used for “system development life cycle.” All usage of “SDLC” in this document is referencing software, not 
systems. 
 is a formal or informal methodology for designing, 
creating, and maintaining software (including code built into hardware). There are many 
models for SDLCs, including waterfall, spiral, agile, and — in particular — agile combined with 
software development and IT operations (DevOps) practices. Few SDLC models explicitly 
address software security in detail, so secure software development practices usually need to 
be added to and integrated into each SDLC model. Regardless of which SDLC model is used, 
secure software development practices should be integrated throughout it for three reasons: to 
reduce the number of vulnerabilities in released software, to reduce the potential impact of the 
exploitation of undetected or unaddressed vulnerabilities, and to address the root causes of 
vulnerabilities to prevent recurrences. Vulnerabilities include not just bugs caused by coding 
flaws, but also weaknesses caused by security configuration settings, incorrect trust 
assumptions, and outdated risk analysis [IR7864].  
Most aspects of security can be addressed multiple times within an SDLC, but in general, the 
earlier in the SDLC that security is addressed, the less effort and cost is ultimately required to 
achieve the same level of security. This principle, known as shifting left, is critically important 
regardless of the SDLC model. Shifting left minimizes any technical debt that would require 
remediating early security flaws late in development or after the software is in production. 
Shifting left can also result in software with stronger security and resiliency.  
There are many existing documents on secure software development practices, including those 
listed in the References section. This document does not introduce new practices or define new 
terminology. Instead, it describes a set of high-level practices based on established standards, 
guidance, and secure software development practice documents. These practices, collectively 
called the Secure Software Development Framework (SSDF), are intended to help the target 
audiences achieve secure software development objectives. Many of the practices directly 
involve the software itself, while others indirectly involve it (e.g., securing the development 
environment). 
Future work may expand on this publication and potentially cover topics such as how the SSDF 
may apply to and vary for particular software development methodologies and associated 
practices like DevOps, how an organization can transition from their current software 
development practices to also incorporating the SSDF practices, and how the SSDF could be 
applied in the context of open-source software. Future work will likely take the form of use 
cases so that the insights will be more readily applicable to specific types of development 
environments, and it will likely include collaboration with the open-source community and 
other groups and organizations.  
This document identifies secure software development practices but does not prescribe how to 
implement them. The focus is on the outcomes of the practices to be implemented rather than 
 


## Page 13

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
3 
212 
213 
214 
215 
216 
217 
218 
219 
220 
221 
222 
223 
224 
225 
226 
227 
228 
229 
230 
231 
232 
233 
234 
235 
236 
237 
238 
239 
240 
241 
242 
243 
244 
245 
on the tools, techniques, and mechanisms used to do so. Advantages of specifying the practices 
at a high level include the following:  
• They can be used by organizations in any sector or community, regardless of size or 
cybersecurity sophistication.  
• They can be applied to software developed to support information technology (IT), 
industrial control systems (ICS), cyber-physical systems (CPS), or the Internet of Things 
(IoT).  
• They can be integrated into any existing software development workflow and 
automated toolchain without negatively affecting organizations that already have 
robust secure software development practices in place.  
• They are broadly applicable, not specific to particular technologies, platforms, 
programming languages, SDLC models, development environments, operating 
environments, or tools.  
• They can help an organization document its secure software development practices 
today and define its future target practices as part of its continuous improvement 
process.  
• They can assist an organization currently using a classic software development model in 
transitioning its secure software development practices for use with a modern software 
development model (e.g., agile, DevOps).  
• They can help organizations understand the secure software development practices of 
their suppliers.  
This document provides a common language to describe fundamental secure software 
development practices. This is similar to the approach taken by the Framework for Improving 
Critical Infrastructure Cybersecurity, also known as the NIST Cybersecurity Framework 
[NISTCSF].2
2 The SSDF practices may help support the NIST Cybersecurity Framework Functions, Categories, and Subcategories, but the SSDF practices do 
not map to them and are typically the responsibility of different parties. Developers can adopt SSDF practices, and the outcomes of their work 
could help organizations with their operational security in support of the Cybersecurity Framework. 
 Expertise in secure software development is not required to understand the 
practices. The common language helps facilitate communications about secure software 
practices among both internal and external organizational stakeholders, such as:  
• Business owners, software developers, project managers and leads, cybersecurity 
professionals, and operations and platform engineers within an organization who need 
to clearly communicate with each other about secure software development  
• Software acquirers, including federal agencies and other organizations, that want to 
define required or desired characteristics for software in their acquisition processes in 
order to have higher-quality software (particularly with fewer significant security 
vulnerabilities)3
3 Future work may provide more practical guidance for software acquirers on how they can leverage the SSDF in specific use cases. 
  
 


## Page 14

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
4 
246 
247 
248 
249 
250 
251 
252 
253 
254 
255 
256 
257 
258 
259 
260 
261 
262 
263 
264 
265 
266 
267 
268 
269 
270 
271 
272 
273 
274 
275 
276 
277 
278 
279 
280 
• Software producers (e.g., commercial-off-the-shelf [COTS] product vendors, 
government-off-the-shelf [GOTS] software developers, software developers working 
within or on behalf of software acquirer organizations) that want to integrate secure 
software development practices throughout their SDLCs, express their secure software 
practices to their customers, or define requirements for their suppliers  
This document’s practices are not based on the assumption that all organizations have the 
same security objectives and priorities. Rather, the recommendations reflect that each 
software producer may have unique security assumptions, and each software acquirer may 
have unique security needs and requirements. While the aim is for each software producer to 
follow all applicable practices, the expectation is that the degree to which each practice is 
implemented and the formality of the implementation will vary based on the producer’s 
security assumptions. The practices provide flexibility for implementers, but they are also clear 
to avoid leaving too much open to interpretation.  
Although most of these practices are relevant to any software development effort, some are 
not. For example, if developing a particular piece of software does not involve using a compiler, 
there would be no need to follow a practice on configuring the compiler to improve executable 
security. Some practices are foundational, while others are more advanced and depend on 
certain foundational practices already being in place. Moreover, the practices are not equally 
important for all cases.  
Factors such as risk, cost, feasibility, and applicability should be considered when deciding 
which practices to use and how much time and resources to devote to each practice.4
4 Organizations seeking guidance on how to get started with secure software development can consult many publicly available references, such 
as “SDL That Won’t Break the Bank” by Steve Lipner from SAFECode (https://i.blackhat.com/us-18/Thu-August-9/us-18-Lipner-SDL-For-The-
Rest-Of-Us.pdf), “Application Software Security and the CIS Controls: A Reference Paper” by Steve Lipner and Stacy Simpson from SAFECode 
(https://safecode.org/resource-publications/cis-controls/), and “Simplified Implementation of the Microsoft SDL” by Microsoft 
(https://www.microsoft.com/en-us/download/details.aspx?id=12379).   
 
Automatability is also an important factor to consider, especially when implementing practices 
at scale. The practices, tasks, and implementation examples represent a starting point to 
consider; they are meant to be changed and customized, and they are not prioritized. Any 
stated frequency for performing practices is notional. The intention of the SSDF is not to create 
a checklist to follow but to provide a basis for planning and implementing a risk-based approach 
to adopting secure software development practices. 
The responsibility for implementing the practices may be distributed among different 
organizations based on the delivery of the software and services (e.g., infrastructure as a 
service, software as a service, platform as a service, container as a service, serverless). In these 
situations, it likely follows a shared responsibility model involving the platform/service 
providers and the tenant organization that is consuming those platforms/services. The tenant 
organization should establish an agreement with the providers that specifies which party is 
responsible for each practice and task and how each provider will attest to their conformance 
with the agreement. 
 


## Page 15

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
5 
281 
282 
283 
284 
285 
286 
287 
288 
289 
290 
291 
292 
293 
294 
295 
296 
297 
298 
299 
300 
301 
302 
303 
304 
305 
306 
307 
308 
309 
310 
311 
312 
313 
314 
315 
316 
317 
318 
2. Secure Software Development Framework  
This document defines version 1.2 of the Secure Software Development Framework (SSDF) with 
fundamental, sound, and secure recommended practices based on established secure software 
development practice documents. The practices are organized into four groups:  
1. Prepare the Organization (PO): Organizations should ensure that their people, 
processes, and technology are prepared to perform secure software development at the 
organization level. Many organizations will find some PO practices to also be applicable 
to subsets of their software development, like individual development groups or 
projects.  
2. Protect the Software (PS): Organizations should protect all components of their 
software from tampering and unauthorized access.  
3. Produce Well-Secured Software (PW): Organizations should produce well-secured 
software with minimal security vulnerabilities in its releases.  
4. Respond to Vulnerabilities (RV): Organizations should identify residual vulnerabilities in 
their software releases and respond appropriately to address those vulnerabilities and 
prevent similar ones from occurring in the future.  
Each practice definition includes the following elements:  
• Practice: The name of the practice, a unique identifier, and a brief explanation of what 
the practice is and why it is beneficial  
• Tasks: One or more actions that may be needed to perform a practice  
• Notional Implementation Examples: One or more notional examples of types of tools, 
processes, or other methods that could be used to help implement a task. No examples 
or combination of examples are required, and the stated examples are not the only 
feasible options. Some examples may not be applicable to certain organizations and 
situations.  
• References: Pointers to one or more established secure development practice 
documents and their mappings to a particular task. Not all references will apply to all 
instances of software development.  
Table 1 defines the practices. They are only a subset of what an organization may need to do. 
The information in the table is space-constrained; much more information on each practice can 
be found in the references. Additionally, the order of the practices, tasks, and notional 
implementation examples in the table is not intended to imply the sequence of implementation 
or the relative importance of any practice, task, or example.  
The table uses terms like “sensitive data,” “qualified person,” and “well-secured,” which are not 
defined in this publication. Organizations that adopt the SSDF should define these terms in the 
context of their own environments and use cases. The same is true for the names of 
environments, like “development,” “build,” “staging,” “integration,” “test,” “production,” and 
“distribution,” which vary widely among organizations and projects. Enumerating your 


## Page 16

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
6 
environments is necessary in order to properly secure them and prevent lateral movement of 
319 
320 
321 
attackers from environment to environment.  
 
 


## Page 17

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
7 
Table 1. Secure Software Development Framework (SSDF) Version 1.2 
322 
Practices 
Tasks 
Notional Implementation Examples 
References 
Prepare the Organization (PO) 
Define Security 
Requirements for 
Software Development 
(PO.1): Ensure that 
security requirements for 
software development 
are known at all times so 
that they can be taken 
into account throughout 
the SDLC and the 
duplication of effort can 
be minimized because 
the requirements 
information can be 
collected once and 
shared. This includes 
requirements from 
internal sources (e.g., the 
organization’s policies, 
business objectives, and 
risk management 
strategy) and external 
sources (e.g., applicable 
laws and regulations). 
PO.1.1: Identify and 
document all security 
requirements for the 
organization’s software 
development infrastructures 
and processes, and maintain 
the requirements over time. 
Example 1: Define policies for securing 
software development infrastructures and 
their components, including development 
endpoints, throughout the SDLC and 
maintaining that security. 
Example 2: Define policies for securing 
software development processes 
throughout the SDLC and maintaining that 
security, including for open-source and 
other third-party software components 
utilized by software being developed. 
Example 3: Review and update security 
requirements at least annually, or sooner if 
there are new requirements from internal 
or external sources, or if a major security 
incident targeting software development 
infrastructure has occurred.  
Example 4: Educate affected individuals on 
impending changes to requirements. 
[BSAFSS]: SM.3, DE.1, IA.1, IA.2  
[BSIMM]: CP1.1, CP1.3, SR1.1, SR2.2, SE1.2, 
SE2.6 
[IEC62443]: SM-7, SM-9 
[NISTCSF]: ID.GV-3 
[OWASPASVS]: 1.1.1 
[OWASPMASVS]: 1.10 
[OWASPSAMM]: PC1-A, PC1-B, PC2-A 
[PCISSLC]: 2.1, 2.2 
[SCFPSSD]: Planning the Implementation and 
Deployment of Secure Development Practices 
[SP80053]: AT-03, CM-01, PL-08, PM-01, SA-01, 
SA-02, SA-08, SA-10, SA-15, SA-17, SR-01, SR-03, 
SR-05 
[SP800160]: 3.1.2, 3.2.1, 3.2.2, 3.3.1, 3.4.2, 3.4.3 
[SP800161]: AT-03, CM-01, PL-07, PL-08, SR-05 
[SP800181]: T0414; K0003, K0039, K0044, K0157, 
K0168, K0177, K0211, K0260, K0261, K0262, 
K0524; S0010, S0357, S0368; A0033, A0123, 
A0151 
PO.1.2: Identify and 
document all security 
requirements for 
organization-developed 
software to meet, and 
maintain the requirements 
over time. 
Example 1: Define policies that specify risk-
based software architecture and design 
requirements, such as making code 
modular to facilitate code reuse and 
updates, isolating security components 
from other components during execution, 
avoiding undocumented commands and 
settings, using consensus standards where 
available, and providing features that will 
aid software acquirers with the secure 
deployment, operation, and maintenance 
of the software, including secure default 
configurations. 
BSAFSS: SC.1-1, SC.2, PD.1-1, PD.1-2, PD.1-3, 
PD.2-2, SI, PA, CS, AA, LO, EE 
BSIMM: SM1.1, SM1.4, SM2.2, CP1.1, CP1.2, 
CP1.3, CP2.1, CP2.3, AM1.2, SFD1.1, SFD2.1, 
SFD3.2, SR1.1, SR1.3, SR2.2, SR3.3, SR3.4 
IEC62443: SR-3, SR-4, SR-5, SD-4 
[ISO27034]: 7.3.2 
[MSSDL]: 2, 5 
NISTCSF: ID.GV-3 
OWASPMASVS: 1.12 
OWASPSAMM: PC1-A, PC1-B, PC2-A, PC3-A, SR1-
A, SR1-B, SR2-B, SA1-B, IR1-A 
PCISSLC: 2.1, 2.2, 2.3, 3.3 


## Page 18

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
8 
Practices 
Tasks 
Notional Implementation Examples 
References 
Example 2: Define policies that specify the 
security requirements for the 
organization’s software, and verify 
compliance at key points in the SDLC (e.g., 
classes of software flaws verified by gates, 
responses to vulnerabilities discovered in 
released software). 
Example 3: Analyze the risk of applicable 
technology stacks (e.g., languages, 
environments, deployment models), and 
recommend or require the use of stacks 
that will reduce risk compared to others. 
Example 4: Define policies that specify 
what needs to be archived for each 
software release (e.g., code, package files, 
third-party libraries, documentation, data 
inventory) and how long it needs to be 
retained based on the SDLC model, 
software end-of-life, and other factors.  
Example 5: Ensure that policies cover the 
entire software life cycle, including 
notifying users of the impending end of 
software support and the date of software 
end-of-life. 
Example 6: Review all security 
requirements at least annually, sooner if 
there are new requirements from internal 
or external sources, if a major vulnerability 
is discovered in released software, or if a 
major security incident targeting 
organization-developed software has 
occurred.  
Example 7: Establish and follow processes 
for handling requirement exception 
requests, including periodic reviews of all 
SCFPSSD: Establish Coding Standards and 
Conventions 
SP80053: CA-03, CM-08, PM-01, PM-08, PM-18, 
PM-30, RA-03, SA-02, SA-04, SR-02 
SP800160: 3.1.2, 3.2.1, 3.3.1 
SP800161: CM-02, CM-07, PM-30, RA-03, RA-09, 
SC-07 
SP800181: T0414; K0003, K0039, K0044, K0157, 
K0168, K0177, K0211, K0260, K0261, K0262, 
K0524; S0010, S0357, S0368; A0033, A0123, 
A0151 


## Page 19

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
9 
Practices 
Tasks 
Notional Implementation Examples 
References 
approved exceptions. 
PO.1.3: Communicate 
requirements to all third 
parties who will provide 
commercial software 
components to the 
organization for reuse by the 
organization’s own 
software. [Formerly PW.3.1] 
Example 1: Define a core set of security 
requirements for software components, 
and include it in acquisition documents, 
software contracts, and other agreements 
with third parties. 
Example 2: Define security-related criteria 
for selecting software, such as a third 
party’s vulnerability disclosure program, 
product security incident response 
capabilities, or adherence to their 
organization-defined practices. 
Example 3: Require third parties to attest 
that their software complies with the 
organization’s security requirements. 
Example 4: Require third parties to provide 
provenance5
5 Provenance is “the chronology of the origin, development, ownership, location, and changes to a system or system component and associated data. It may also include personnel and processes used 
to interact with or make modifications to the system, component, or associated data” [SP80053]. 
 data and integrity verification 
mechanisms for all components of their 
software. 
Example 5: Establish and follow processes 
to address risk when there are security 
requirements that third-party software 
components to be acquired do not meet,  
including periodic reviews of all approved 
exceptions to requirements. 
BSAFSS: SM.1, SM.2, SM.2-1, SM.2-4 
BSIMM: CP2.4, CP3.2, SR2.5, SR3.2 
[IDASOAR]: 19, 21 
IEC62443: SM-9, SM-10 
MSSDL: 7 
NISTCSF: ID.SC-3 
OWASPSAMM: SR3-A 
[SCAGILE]: Tasks Requiring the Help of Security 
Experts 8 
SCFPSSD: Manage Security Risk Inherent in the 
Use of Third-Party Components 
[SCSIC]: Vendor Sourcing Integrity Controls 
SP80053: CA-03, SA-04, SA-21 
SP800160: 3.1.1, 3.1.2 
SP800181: T0203, T0415; K0039; S0374; A0056, 
A0161 
 


## Page 20

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
10 
Practices 
Tasks 
Notional Implementation Examples 
References 
Implement Roles and 
Responsibilities (PO.2): 
Ensure that everyone 
inside and outside of the 
organization involved in 
the SDLC is prepared to 
perform their SDLC-
related roles and 
responsibilities 
throughout the SDLC. 
PO.2.1: Create new roles 
and alter responsibilities for 
existing roles as needed to 
encompass all parts of the 
SDLC. Periodically review 
and maintain the defined 
roles and responsibilities, 
updating them as needed. 
Example 1: Define SDLC-related roles and 
responsibilities for all members of the 
software development team. 
Example 2: Integrate the security roles into 
the software development team. 
Example 3: Define roles and responsibilities 
for cybersecurity staff, security champions, 
project managers and leads, senior 
management, software developers, 
software testers, software assurance leads 
and staff, product owners, operations, site 
reliability engineers and platform 
engineers, and others involved in the SDLC. 
Example 4: Conduct an annual review of all 
roles and responsibilities. 
Example 5: Educate affected individuals on 
impending changes to roles and 
responsibilities, and confirm that the 
individuals understand the changes and 
agree to follow them. 
Example 6: Implement and use tools and 
processes to promote communication and 
engagement among individuals with SDLC-
related roles and responsibilities, such as 
creating messaging channels for team 
discussions. 
Example 7: Designate a group of individuals 
or a team as the code owner for each 
project. 
BSAFSS: PD.2-1, PD.2-2 
BSIMM: SM1.1, SM2.3, SM2.7, CR1.7 
IEC62443: SM-2, SM-13 
NISTCSF: ID.AM-6, ID.GV-2 
PCISSLC: 1.2 
SCSIC: Vendor Software Development Integrity 
Controls 
SP80053: AC-02, AC-03, CM-05, CA-07 
SP800160: 3.2.1, 3.2.4, 3.3.1 
SP800181: K0233 


## Page 21

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
11 
Practices 
Tasks 
Notional Implementation Examples 
References 
PO.2.2: Provide role-based 
training for all personnel 
with responsibilities that 
contribute to secure 
development. Periodically 
review personnel proficiency 
and role-based training, and 
update the training as 
needed. 
Example 1: Document the desired 
outcomes of training for each role. 
Example 2: Define the type of training or 
curriculum required to achieve the desired 
outcome for each role. 
Example 3: Create a training plan for each 
role. 
Example 4: Acquire or create training for 
each role; acquired training may need to be 
customized for the organization. 
Example 5: Measure outcome performance 
to identify areas where changes to training 
may be beneficial. 
BSAFSS: PD.2-2 
BSIMM: T1.1, T1.7, T1.8, T2.5, T2.8, T2.9, T3.1, 
T3.2, T3.4 
IEC62443: SM-4 
MSSDL: 1 
NISTCSF: PR.AT 
OWASPSAMM: EG1-A, EG2-A 
PCISSLC: 1.3 
SCAGILE: Operational Security Tasks 14, 15; Tasks 
Requiring the Help of Security Experts 1 
SCFPSSD: Planning the Implementation and 
Deployment of Secure Development Practices 
SCSIC: Vendor Software Development Integrity 
Controls 
SP80053: AT-03, SA-16 
SP800160: 3.2.4, 3.2.6 
SP800161: AT-03 
SP800181: OV-TEA-001, OV-TEA-002; T0030, 
T0073, T0320; K0204, K0208, K0220, K0226, 
K0243, K0245, K0252; S0100, S0101; A0004, 
A0057 
PO.2.3: Obtain upper 
management or authorizing 
official commitment to 
secure development, and 
convey that commitment to 
all with development-
related roles and 
responsibilities. 
Example 1: Appoint a single leader (e.g., a 
senior executive or C-suite level sponsor) 
or a leadership team to be responsible for 
the entire secure software development 
process, including being accountable for 
releasing software to production and 
delegating responsibilities as appropriate. 
Example 2: Increase authorizing officials’ 
awareness of the risks of developing 
software without integrating security 
throughout the development life cycle and 
the risk mitigation provided by secure 
development practices. 
Example 3: Assist upper management in 
incorporating secure development support 
BSIMM: SM1.3, SM2.7, CP2.5 
NISTCSF: ID.RM-1, ID.SC-1 
OWASPSAMM: SM1.A 
PCISSLC: 1.1 
SP80053: PM-03 
SP800181: T0001, T0004 


## Page 22

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
12 
Practices 
Tasks 
Notional Implementation Examples 
References 
into their communications with personnel 
with development-related roles and 
responsibilities. 
Example 4: Educate all personnel with 
development-related roles and 
responsibilities on upper management’s 
commitment to secure development and 
the importance of secure development to 
the organization. 
Implement Supporting 
Toolchains (PO.3): Use 
automation to reduce 
human effort and 
improve the accuracy, 
reproducibility, usability, 
and comprehensiveness 
of security practices 
throughout the SDLC, as 
well as provide a way to 
document and 
demonstrate the use of 
these practices. 
Toolchains and tools may 
PO.3.1: Specify which tools 
or tool types must or should 
be included in each 
toolchain to mitigate 
identified risks, as well as 
how the toolchain 
components are to be 
integrated with each other. 
Example 1: Define categories of toolchains, 
and specify the mandatory tools or tool 
types to be used for each category. 
Example 2: Identify security tools to 
integrate into the developer toolchain. 
Example 3: Define what information is to 
be passed between tools and what data 
formats are to be used. 
Example 4: Evaluate tools’ signing 
capabilities to create immutable 
records/logs for auditability within the 
toolchain. 
Example 5: Use automated technology for 
toolchain management and orchestration. 
BSIMM: CR1.4, ST1.4, ST2.5, SE2.7 
[CNCFSSCP]: Securing Materials—Verification; 
Securing Build Pipelines—Verification, 
Automation, Secure Authentication/Access; 
Securing Artefacts—Verification; Securing 
Deployments—Verification  
MSSDL: 8 
OWASPSAMM: IR2-B, ST2-B 
SCAGILE: Tasks Requiring the Help of Security 
Experts 9 
SCSIC: Vendor Software Delivery Integrity 
Controls 
SP80053: CM-08, SA-15, SA-17, SR-09 
SP800161: CM-08, SR-09 
SP800181: K0013, K0178 


## Page 23

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
13 
Practices 
Tasks 
Notional Implementation Examples 
References 
be used at different 
levels of the organization 
(e.g., organization-wide, 
project-specific) and may 
address a particular part 
of the SDLC, like a build 
pipeline. 
PO.3.2: Follow 
recommended security 
practices to deploy, operate, 
and maintain tools and 
toolchains. 
Example 1: Evaluate, select, and acquire 
tools, and assess the security of each tool. 
Example 2: Integrate tools with other tools 
and existing software development 
processes and workflows. 
Example 3: Use code-based configuration 
for toolchains (e.g., pipelines as code, 
toolchains as code). 
Example 4: Implement the technologies 
and processes needed for reproducible 
builds. 
Example 5: Update, upgrade, or replace 
tools as needed to address tool 
vulnerabilities or add new tool capabilities. 
Example 6: Continuously monitor tools and 
tool logs for potential operational and 
security issues, including policy violations 
and anomalous behavior. 
Example 7: Regularly verify the integrity 
and check the provenance of each tool to 
identify potential problems. 
Example 8: See PW.6 regarding compiler, 
interpreter, and build tools. 
Example 9: See PO.5 regarding 
implementing and maintaining secure 
environments. 
BSAFSS: DE.2 
BSIMM: SR1.1, SR1.3, SR3.4 
CNCFSSCP: Securing Build Pipelines—
Verification, Automation, Controlled 
Environments, Secure Authentication/Access; 
Securing Artefacts—Verification, Automation, 
Controlled Environments, Encryption; Securing 
Deployments—Verification, Automation 
IEC62443: SM-7 
[IR8397]: 2.2 
OWASPASVS: 1.14.3, 1.14.4, 14.1, 14.2 
OWASPMASVS: 7.9 
[OWASPSCVS]: 3, 5 
SCAGILE: Tasks Requiring the Help of Security 
Experts 9 
SCFPSSD: Use Current Compiler and Toolchain 
Versions and Secure Compiler Options 
SCSIC: Vendor Software Delivery Integrity 
Controls 
SP80053: CM-06, CM-08, CM-10, CM-11, CM-14, 
SA-15, SA-17, SR-09 
SP800161: CM-06, CM-08, SR-09 
SP800181: K0013, K0178 
PO.3.3: Configure tools to 
generate artifacts6
6 An artifact is “a piece of evidence” [IR7692]. Evidence is “grounds for belief or disbelief; data on which to base proof or to establish truth or falsehood” [SP800160]. Artifacts provide records of 
secure software development practices. 
 of their 
support of secure software 
development practices as 
defined by the organization. 
Example 1: Use existing tooling (e.g., 
workflow tracking, issue tracking, value 
stream mapping) to create an audit trail of 
the secure development-related actions 
that are performed for continuous 
improvement purposes. 
BSAFSS: PD.1-5 
BSIMM: SM1.4, SM3.4, SR1.3 
CNCFSSCP: Securing Build Pipelines—
Verification, Automation, Controlled 
Environments; Securing Artefacts—Verification 
IEC62443: SM-12, SI-2 
 


## Page 24

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
14 
Practices 
Tasks 
Notional Implementation Examples 
References 
Example 2: Determine how often the 
collected information should be audited, 
and implement the necessary processes. 
Example 3: Establish and enforce security 
and retention policies for artifact data. 
Example 4: Assign responsibility for 
creating any needed artifacts that tools 
cannot generate. 
MSSDL: 8 
OWASPSAMM: PC3-B 
OWASPSCVS: 3.13, 3.14 
PCISSLC: 2.5 
SCAGILE: Tasks Requiring the Help of Security 
Experts 9 
SCSIC: Vendor Software Delivery Integrity 
Controls 
SP80053: AC-02, AU-03, AU-06, AU-07, AU-09, 
AU-12, CM-06, SA-15, SI-06, SI-12 
SP800161: AU-06, CM-06 
SP800181: K0013; T0024 
Define and Use Criteria 
for Software Security 
Checks (PO.4): Help 
ensure that the software 
resulting from the SDLC 
meets the organization’s 
expectations by defining 
and using criteria for 
checking the software’s 
security during 
development. 
PO.4.1: Define criteria for 
software security checks and 
track them throughout the 
SDLC. 
Example 1: Ensure that the criteria 
adequately indicate how effectively 
security risk is being managed. 
Example 2: Define key performance 
indicators (KPIs), key risk indicators (KRIs), 
vulnerability severity scores, and other 
measures for software security. 
Example 3: Add software security criteria 
to existing checks (e.g., the Definition of 
Done in agile SDLC methodologies). 
Example 4: Review the artifacts generated 
as part of the software development 
workflow system to determine whether 
they meet the criteria.  
Example 5: Record security check 
approvals, rejections, and exception 
requests as part of the workflow and 
tracking system. 
Example 6: Analyze collected data in the 
context of the security successes and 
failures of each development project, and 
use the results to improve the SDLC. 
BSAFSS: TV.2-1, TV.5-1 
BSIMM: SM1.4, SM2.1, SM2.2, SM2.6, SM3.3, 
CP2.2 
IEC62443: SI-1, SI-2, SVV-3 
ISO27034: 7.3.5 
MSSDL: 3 
OWASPSAMM: PC3-A, DR3-B, IR3-B, ST3-B 
PCISSLC: 3.3 
SP80053: CM-09, SA-11, SA-15, SA-15(01), SI-06 
SP800160: 3.2.1, 3.2.5, 3.3.1 
SP800161: SA-11 
SP800181: K0153, K0165 


## Page 25

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
15 
Practices 
Tasks 
Notional Implementation Examples 
References 
PO.4.2: Implement 
processes and mechanisms 
to gather and safeguard 
necessary information in 
support of the criteria. 
Example 1: Use the toolchain to 
automatically gather information that 
informs security decision-making. 
Example 2: Deploy additional tools if 
needed to support the generation and 
collection of information supporting the 
criteria. 
Example 3: Automate decision-making 
processes utilizing the criteria, and 
periodically review these processes. 
Example 4: Only allow authorized 
personnel to access the gathered 
information, and prevent any alteration or 
deletion of the information. 
BSAFSS: PD.1-4, PD.1-5 
BSIMM: SM1.4, SM2.1, SM2.2, SM3.4 
IEC62443: SI-1, SVV-1, SVV-2, SVV-3, SVV-4 
OWASPSAMM: PC3-B 
PCISSLC: 2.5 
SCSIC: Vendor Software Delivery Integrity 
Controls 
SP80053: SA-11, SA-15, SA-15(01), SA-15(11), SI-
12 
SP800160: 3.2.5, 3.3.7 
SP800161: SA-11 
SP800181: T0349; K0153 
Implement and Maintain 
Secure Environments for 
Software Development 
(PO.5): Ensure that all 
components of the 
environments for 
software development 
are strongly protected 
from internal and 
external threats to 
prevent compromises of 
the environments or the 
software being 
developed or maintained 
within them. Examples of 
environments for 
software development 
include development, 
build, test, and 
distribution 
PO.5.1: Separate and 
protect each environment 
involved in software 
development. 
Example 1: Use multi-factor, risk-based 
authentication and conditional access for 
each environment. 
Example 2: Use network segmentation and 
access controls to separate the 
environments from each other and 
production environments and to separate 
components from each other within each 
non-production environment in order to 
reduce attack surfaces and attackers’ 
lateral movement and privilege/access 
escalation. 
Example 3: Enforce authentication, and 
tightly restrict connections entering and 
exiting each software development 
environment, including minimizing access 
to the internet to only what is necessary. 
Example 4: Minimize direct human access 
to toolchain systems, such as build 
services. Continuously monitor and audit 
all access attempts and all use of privileged 
BSAFSS: DE.1, IA.1, IA.2 
CNCFSSCP: Securing Build Pipelines—Controlled 
Environments 
IEC62443: SM-7 
NISTCSF: PR.AC-5, PR.DS-7 
SCAGILE: Tasks Requiring the Help of Security 
Experts 11 
SCSIC: Vendor Software Delivery Integrity 
Controls 
SP80053: AC-04, CM-02, CM-12, PL-08, SA-03, 
SA-03(01), SA-08, SA-15, SA-17, SC-07, SC-07(01), 
SC-07(29) 
SP800161: AC-04, CM-02, CM-12, PL-08, SA-03, 
SC-07 
SP800181: OM-NET-001, SP-SYS-001; T0019, 
T0023, T0144, T0160, T0262, T0438, T0484, 
T0485, T0553; K0001, K0005, K0007, K0033, 
K0049, K0056, K0061, K0071, K0104, K0112, 
K0179, K0326, K0487; S0007, S0084, S0121; 
A0048 


## Page 26

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
16 
Practices 
Tasks 
Notional Implementation Examples 
References 
environments. 
access. 
Example 5: Minimize the use of 
production-environment software and 
services from non-production 
environments. 
Example 6: Regularly log, monitor, and 
audit trust relationships for authorization 
and access between the environments and 
between the components within each 
environment. 
Example 7: Continuously log and monitor 
operations and alerts across all 
components of the development 
environment to detect, respond, and 
recover from attempted and actual cyber 
incidents. 
Example 8: Configure security controls and 
other tools involved in separating and 
protecting the environments to generate 
artifacts for their activities. 
Example 9: Continuously monitor all 
software deployed in each environment for 
new vulnerabilities, and respond to 
vulnerabilities appropriately following a 
risk-based approach. 
Example 10: Configure and implement 
measures to secure the environments’ 
hosting infrastructures following a zero 
trust architecture.7
7 See SP 800-207, Zero Trust Architecture, for additional information (https://doi.org/10.6028/NIST.SP.800-207). 
 
 


## Page 27

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
17 
Practices 
Tasks 
Notional Implementation Examples 
References 
PO.5.2: Secure and harden 
development endpoints 
(e.g., for software designers, 
developers, testers, 
builders) to perform 
development-related tasks 
using a risk-based approach. 
Example 1: Configure each development 
endpoint based on approved hardening 
guides and checklists (e.g., enable FIPS-
compliant encryption of all sensitive data at 
rest and in transit). 
Example 2: Configure development 
endpoints and resources to provide the 
least functionality needed by users and 
services and to enforce the principle of 
least privilege. 
Example 3: Continuously monitor the 
security posture of all development 
endpoints, including monitoring and 
auditing all use of privileged access. 
Example 4: Configure security controls and 
other tools involved in securing and 
hardening development endpoints to 
generate artifacts for their activities. 
Example 5: Require multi-factor 
authentication for all access to 
development endpoints and resources. 
Example 6: Provide dedicated development 
endpoints on non-production networks for 
performing all development-related tasks. 
Provide separate endpoints on production 
networks for all other tasks. 
Example 7: Configure each development 
endpoint following a zero trust 
architecture. 
BSAFSS: DE.1-1, IA.1, IA.2 
IEC62443: SM-7 
NISTCSF: PR.AC-4, PR.AC-7, PR.IP-1, PR.IP-3, 
PR.IP-12, PR.PT-1, PR.PT-3, DE.CM 
SCAGILE: Tasks Requiring the Help of Security 
Experts 11 
SCSIC: Vendor Software Delivery Integrity 
Controls 
SP80053: CM-02, CM-03, CM-04, CM-06, CM-14, 
SA-15, SA-17 
SP800161: CM-02, CM-03, CM-06 
SP800181: OM-ADM-001, SP-SYS-001; T0484, 
T0485, T0489, T0553; K0005, K0007, K0077, 
K0088, K0130, K0167, K0205, K0275; S0076, 
S0097, S0121, S0158; A0155 


## Page 28

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
18 
Practices 
Tasks 
Notional Implementation Examples 
References 
Define and Implement a 
Continuous Process 
Improvement Plan 
(PO.6): Identify and 
execute improvements 
to cybersecurity 
processes and 
procedures throughout 
the SDLC across all SSDF 
practices. 
PO.6.1: Update and improve 
software development 
environments in response to 
new threats and as new 
tools are included in the 
development process. 
Example 1: Add new scanning tools or 
update the configurations of existing tools 
to check for malicious content in artifacts 
received from suppliers. Actions could be 
executed as part of a response to an 
incident or based on threat reports. 
Example 2: Improve logging and audit 
capabilities in development environments 
by working with internal security teams to 
identify the best format, events to capture, 
and level of granularity that enable quick 
reconstruction of security-related actions. 
Example 3: Incorporate and adapt zero 
trust capabilities as they become available 
in underlying IT and development 
infrastructures. 
[NISTCSF20]: ID.IM 
SP80053: CM-09, RA-03, SA-15 
PO.6.2: Identify new 
processes, tools, and 
techniques that can help 
avoid software errors (see 
PW.7, RV.3.3). 
Example 1: Use new languages or features 
in existing languages that eliminate classes 
of vulnerabilities. 
Example 2: Evaluate and adopt tools that 
expand testing coverage in response to 
known vulnerabilities. 
Example 3: Improve logging capabilities in 
software by working with customers and 
security logging vendors or tools to identify 
the best format, events to capture, and 
level of granularity that enable quick 
reconstruction of security-related actions. 
NISTCSF20: ID.IM 
SP80053: SA-15 
PO.6.3: Improve 
vulnerability response 
processes, and periodically 
review prior decisions (see 
RV.2.2). 
Example 1: Periodically review decisions, 
particularly if a decision to not provide a 
software update is made in favor of some 
other mitigation, and the implementation 
of measures to identify customer impact 
over time. 
NISTCSF20: ID.IM 
SP80053: RA-05, SA-15 


## Page 29

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
19 
Practices 
Tasks 
Notional Implementation Examples 
References 
Protect Software (PS) 
Protect All Forms of 
Code from Unauthorized 
Access and Tampering 
(PS.1): Help prevent 
unauthorized changes to 
code, both inadvertent 
and intentional, which 
could circumvent or 
negate the intended 
security characteristics of 
the software. For code 
that is not intended to be 
publicly accessible, this 
helps prevent the theft 
of the software and may 
make it more difficult or 
time-consuming for 
attackers to find 
vulnerabilities in the 
software. 
PS.1.1: Store all forms of 
code – including source 
code, executable code, and 
configuration as code –  
based on the principle of 
least privilege so that only 
authorized personnel, tools, 
and services have access. 
Example 1: Store all source code and 
configuration as code in a code repository, 
and restrict access to it based on the 
nature of the code. For example, open-
source code intended for public access may 
need its integrity and availability protected; 
other code may also need its confidentiality 
protected. 
Example 2: Use version control features of 
the repository to track all changes made to 
the code with accountability to the 
individual account. 
Example 3: Use commit signing for code 
repositories. 
Example 4: Have the code owner review 
and approve all changes made to the code 
by others. 
Example 5: Use code signing8
8 For more information on code signing, see NIST Cybersecurity White Paper, Security Considerations for Code Signing (https://doi.org/10.6028/NIST.CSWP.01262018). 
 to help 
protect the integrity of executables. 
Example 6: Use cryptography (e.g., 
cryptographic hashes) to help protect file 
integrity. 
BSAFSS: IA.1, IA.2, SM.4-1, DE.1-2 
BSIMM: SE2.4 
CNCFSSCP: Securing the Source Code—
Verification, Automation, Controlled 
Environments, Secure Authentication; Securing 
Materials—Automation 
IDASOAR: Fact Sheet 25 
IEC62443: SM-6, SM-7, SM-8 
NISTCSF: PR.AC-4, PR.DS-6, PR.IP-3 
OWASPASVS: 1.10, 10.3.2 
OWASPMASVS: 7.1 
OWASPSAMM: OE3-B 
PCISSLC: 5.1, 6.1 
SCSIC: Vendor Software Delivery Integrity 
Controls, Vendor Software Development 
Integrity Controls 
SP80053: AC-03, AC-06, CM-05, SA-10, SC-12, SC-
28, SI-12 
SP800161: AC-03, SC-28 
Provide a Mechanism for 
Verifying Software 
Release Integrity (PS.2): 
Help software acquirers 
ensure that the software 
they acquire is legitimate 
and has not been 
tampered with. 
PS.2.1: Make software 
integrity verification 
information available to 
software acquirers. 
Example 1: Post cryptographic hashes for 
release files on a well-secured website. 
Example 2: Use an established certificate 
authority for code signing so that 
consumers’ operating systems or other 
tools and services can confirm the validity 
of signatures before use. 
Example 3: Periodically review the code 
signing processes, including certificate 
BSAFSS: SM.4, SM.5, SM.6 
BSIMM: SE2.4 
CNCFSSCP: Securing Deployments—Verification 
IEC62443: SM-6, SM-8, SUM-4 
NISTCSF: PR.DS-6 
[NISTLABEL]: 2.2.2.4 
OWASPSAMM: OE3-B 
OWASPSCVS: 4 
PCISSLC: 6.1, 6.2 
SCSIC: Vendor Software Delivery Integrity 
 


## Page 30

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
20 
Practices 
Tasks 
Notional Implementation Examples 
References 
renewal, rotation, revocation, and 
protection. 
Controls 
SP80053: AU-07, SA-05, SA-08, SA-11 
SP800161: SA-11 
SP800181: K0178 
Archive and Protect Each 
Software Release (PS.3): 
Preserve software 
releases in order to help 
identify, analyze, and 
eliminate vulnerabilities 
discovered in the 
software after release. 
PS.3.1: Securely archive the 
necessary files and 
supporting data (e.g., 
integrity verification 
information, provenance 
data) to be retained for each 
software release. 
Example 1: Store the release files, images, 
and other associated data in repositories 
following the organization’s established 
policy. Allow read-only access to them by 
necessary personnel and no access by 
anyone else. 
Example 2: Store and protect release 
integrity verification information and 
provenance data, such as by keeping it in a 
separate location from the release files or 
by signing the data. 
BSAFSS: PD.1-5, DE.1-2, IA.2 
CNCFSSCP: Securing Artefacts—Automation, 
Controlled Environments, Encryption; Securing 
Deployments—Verification  
IDASOAR: 25 
IEC62443: SM-6, SM-7 
NISTCSF: PR.IP-4 
OWASPSCVS: 1, 3.18, 3.19, 6.3 
PCISSLC: 5.2, 6.1, 6.2 
SCSIC: Vendor Software Delivery Integrity 
Controls 
SP80053: CM-08, CM-12, CP-06, CP-09, MP-02, 
MP-03, MP-04, SA-10, SA-15, SA-15(11), SC-08, 
SC-28, SI-12, SR-04 
SP800161: MP-01, SC-28, SC-36, SR-04 
PS.3.2: Collect, safeguard, 
maintain, and share 
provenance data for all 
components of each 
software release (e.g., in a 
software bill of materials 
[SBOM]). 
Example 1: Make the provenance data 
available to software acquirers in 
accordance with the organization’s policies, 
preferably using standards-based formats. 
Example 2: Make the provenance data 
available to the organization’s operations 
and response teams to aid them in 
mitigating software vulnerabilities. 
Example 3: Protect the integrity of 
provenance data, and provide a way for 
recipients to verify provenance data 
integrity. 
Example 4: Update the provenance data 
every time any of the software’s 
components are updated. 
BSAFSS: SM.2 
BSIMM: SE3.6 
CNCFSSCP: Securing Materials—Verification, 
Automation 
[NTIASBOM]: All 
OWASPSCVS: 1.4, 2 
SCSIC: Vendor Software Delivery Integrity 
Controls 
[SCTPC]: MAINTAIN3 
SP80053: CM-08, CM-12, SA-08, SR-03, SR-04 
SP800161: CM-08, CM-12 
Ensure Software 
PS.4.1: Thoroughly test all 
Example 1: Test using configurations and 
SP80053: CM-03, CM-04, SA-11 


## Page 31

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
21 
Practices 
Tasks 
Notional Implementation Examples 
References 
Updates Are Robust and 
Reliable (PS.4): 
Implement robust and 
reliable software update 
strategies, preferably 
allowing customers to 
control any updates to 
the software package 
and application 
configurations. Help 
software acquirers 
maintain operations and 
minimize disruptions by 
ensuring that software 
updates are tested and 
responsibly delivered. 
releases following all 
guidance in PW. 
environments that replicate actual or 
expected customer installations. 
Example 2: Consider using an “early 
access” program to allow customers to test 
updates before general release. 
SP800161: SA-11 
PS.4.2: Use tiered update 
and release strategies, such 
as canaries, staged roll-out, 
and test deployments. 
Example 1: Enable customers to configure 
and identify those systems that they 
consider critical and those that are 
considered safe to receive early updates 
for testing purposes. 
Example 2: Support multiple strategies for 
rolling out updates to customers, including 
staged or segmented rollouts with built-in 
wait times for customer feedback. 
Example 3: Consider the use of 
mechanisms that enable tailored updates 
or that support or provide information for 
troubleshooting problems while still 
maintaining user privacy. 
SP80053: CM-02, CM-06, CM-09, SA-10 
SP800161: CM-02, CM-06 
PS.4.3: Include robust 
rollback mechanisms for 
updates. 
Example 1: Failed software updates 
automatically revert software to the last 
known good configuration, leaving systems 
in a runnable state. 
Example 2: Enable end-user organizations 
to roll back updates on systems as needed. 
Example 3: Implement protection 
mechanisms that prevent unauthorized 
roll-back to vulnerable software versions. 
SP80053: CM-02, CM-09, SA-08, SA-10 
SP800161: CM-02 
PS.4.4: Maintain robust and 
reliable update engines and 
associated infrastructure for 
the delivery of updates. 
Example 1: Make the update engine fault-
tolerant so that it can recover and retry 
downloading an update in the event of 
infrastructure overload. 
Example 2: Have the delivery infrastructure 
for updates degrade gracefully, or refuse 
SP80053: CA-06, CA-07, CM-09, SA-10 
 


## Page 32

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
22 
Practices 
Tasks 
Notional Implementation Examples 
References 
new download attempts until current 
requests have been completed. 
Produce Well-Secured Software (PW) 
Design Software to Meet 
Security Requirements 
and Mitigate Security 
Risks (PW.1): Identify 
and evaluate the security 
requirements for the 
software; determine 
what security risks the 
software is likely to face 
during operation and 
how the software’s 
design and architecture 
should mitigate those 
risks; and justify any 
cases for which risk-
based analysis indicates 
that security 
requirements should be 
relaxed or waived. 
Addressing security 
requirements and risks 
during software design 
(i.e., secure by design) is 
key to improving 
software security and 
also helps improve 
development efficiency. 
PW.1.1: Use forms of risk 
modeling (e.g., threat 
modeling, attack modeling, 
attack surface mapping) to 
help assess the security risk 
for the software. 
Example 1: Train the development team 
(security champions, in particular) or 
collaborate with a risk modeling expert to 
create models and analyze how to use a 
risk-based approach to communicate the 
risks and determine how to address them, 
including implementing mitigations. 
Example 2: Perform more rigorous 
assessments for high-risk areas, such as 
protecting sensitive data and safeguarding 
identification, authentication, and access 
control, including credential management. 
Example 3: Review vulnerability reports 
and statistics for previous software to 
inform the security risk assessment. 
Example 4: Use data classification methods 
to identify and characterize each type of 
data that the software will interact with. 
Example 5: Consider processes for creating 
and sharing under controlled disclosure the 
risk and threat models used during 
software development to inform customer 
risk management decisions. 
BSAFSS: SC.1 
BSIMM: AM1.2, AM1.3, AM1.5, AM2.1, AM2.2, 
AM2.5, AM2.6, AM2.7, SFD2.2, AA1.1, AA1.2, 
AA1.3, AA2.1 
IDASOAR: 1 
IEC62443: SM-4, SR-1, SR-2, SD-1 
IR8397: 2.1 
ISO27034: 7.3.3 
MSSDL: 4 
NISTCSF: ID.RA 
OWASPASVS: 1.1.2, 1.2, 1.4, 1.6, 1.8, 1.9, 1.11, 2, 
3, 4, 6, 8, 9, 11, 12, 13 
OWASPMASVS: 1.6, 1.8, 2, 3, 4, 5, 6 
OWASPSAMM: TA1-A, TA1-B, TA3-B, DR1-A 
PCISSLC: 3.2, 3.3 
SCAGILE: Tasks Requiring the Help of Security 
Experts 3 
SCFPSSD: Threat Modeling 
[SCTTM]: Entire guide 
SP80053: AT-03, CA-02, CA-08, RA-03, SA-08, SA-
11, SA-11(02), SA-11(06), SA-15, SA-15(05), SI-02 
SP800160: 3.3.4, 3.4.5 
SP800161: AT-03, CA-02, RA-03, RA-09 
SP800181: T0038, T0062; K0005, K0009, K0038, 
K0039, K0070, K0080, K0119, K0147, K0149, 
K0151, K0152, K0160, K0161, K0162, K0165, 
K0297, K0310, K0344, K0362, K0487, K0624; 
S0006, S0009, S0022, S0078, S0171, S0229, 
S0248; A0092, A0093, A0107 


## Page 33

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
23 
Practices 
Tasks 
Notional Implementation Examples 
References 
PW.1.2: Track and maintain 
the software’s security 
requirements, risks, and 
design decisions. 
Example 1: Record the response to each 
risk, including how mitigations are to be 
achieved and what the rationales are for 
any approved exceptions to the security 
requirements. Add any mitigations to the 
software’s security requirements. 
Example 2: Maintain records of design 
decisions, risk responses, and approved 
exceptions that can be used for auditing 
and maintenance purposes throughout the 
rest of the software life cycle. 
Example 3: Periodically re-evaluate all 
approved exceptions to the security 
requirements, and implement changes as 
needed. 
BSAFSS: SC.1-1, PD.1-1 
BSIMM: SFD3.1, SFD3.3, AA2.2, AA3.2 
IEC62443: SD-1 
ISO27034: 7.3.3 
MSSDL: 4 
NISTLABEL: 2.2.2.2 
OWASPASVS: 1.1.3, 1.1.4 
OWASPMASVS: 1.3, 1.6 
OWASPSAMM: DR1-B 
PCISSLC: 3.2, 3.3 
SP80053: CA-07, CM-02, CM-03, CM-04, CM-06, 
CM-09, PL-06, PL-08, RA-03, SA-08, SA-10, SA-17 
SP800161: CM-02, CM-03, CM-06, RA-03, RA-09 
SP800181: T0256; K0005, K0038, K0039, K0147, 
K0149, K0160, K0161, K0162, K0165, K0344, 
K0362, K0487; S0006, S0009, S0078, S0171, 
S0229, S0248; A0092, A0107 
PW.1.3: Where appropriate, 
build in support for using 
standardized security 
features and services (e.g., 
enabling software to 
integrate with existing log 
management, identity 
management, access 
control, and vulnerability 
management systems) 
instead of creating 
proprietary implementations 
of security features and 
services. [Formerly PW.4.3] 
Example 1: Maintain one or more software 
repositories of modules for supporting 
standardized security features and services. 
Example 2: Determine secure 
configurations for modules for supporting 
standardized security features and services, 
and make these configurations available 
(e.g., as configuration-as-code) so 
developers can readily use them. 
Example 3: Define criteria for which 
security features and services must be 
supported by software to be developed. 
Example 4: Use common and secure 
logging formats and features. 
Example 5: Ensure that the software 
adheres to the principle of least privilege. 
Identify the minimal functionality needed 
when operating with elevated privileges 
(e.g., kernel space or admin privileges). 
BSAFSS: SI.2-1, SI.2-2, LO.1 
BSIMM: SFD1.1, SFD2.1, SFD3.2, SR1.1, SR3.4 
IEC62443: SD-1, SD-4 
MSSDL: 5 
OWASPASVS: 1.1.6 
OWASPSAMM: SA2-A 
SCFPSSD: Standardize Identity and Access 
Management; Establish Log Requirements and 
Audit Practices 
SP80053: AU-03, CM-02, CM-06, CM-07, PL-09, 
SA-08, SA-17 
SP800161: CM-02, CM-06 


## Page 34

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
24 
Practices 
Tasks 
Notional Implementation Examples 
References 
Design software modules with the minimal 
functionality needed to run with elevated 
privileges, and ensure that all other 
capabilities and functionalities are run with 
lower privileges (e.g., user space or 
application privileges). 
Review the Software 
Design to Verify 
Compliance with 
Security Requirements 
and Risk Information 
(PW.2): Help ensure that 
the software will meet 
the security 
requirements and 
satisfactorily address the 
identified risk 
information. 
PW.2.1: Have 1) a qualified 
person (or people) who 
were not involved with the 
design and/or 2) automated 
processes instantiated in the 
toolchain review the 
software design to confirm 
and enforce that it meets all 
of the security requirements 
and satisfactorily addresses 
the identified risk 
information. 
Example 1: Review the software design to 
confirm that it addresses applicable 
security requirements. 
Example 2: Review the risk models created 
during software design to determine if they 
appear to adequately identify the risks. 
Example 3: Review the software design to 
confirm that it satisfactorily addresses the 
risks identified by the risk models. 
Example 4: Have the software’s designer 
correct failures to meet the requirements. 
Example 5: Change the design and/or the 
risk response strategy if the security 
requirements cannot be met. 
Example 6: Record the findings of design 
reviews to serve as artifacts (e.g., in the 
software specification, in the issue tracking 
system, in the threat model). 
BSAFSS: TV.3 
BSIMM: AA1.1, AA1.2, AA1.3, AA2.1, AA3.1 
IEC62443: SM-2, SR-2, SR-5, SD-3, SD-4, SI-2 
ISO27034: 7.3.3 
OWASPASVS: 1.1.5 
OWASPSAMM: DR1-A, DR1-B 
PCISSLC: 3.2 
SP80053: CA-01, CA-03 
SP800181: T0328; K0038, K0039, K0070, K0080, 
K0119, K0152, K0153, K0161, K0165, K0172, 
K0297; S0006, S0009, S0022, S0036, S0141, 
S0171 
Verify Third-Party 
Software Complies with 
Security Requirements 
(PW.3): Moved to PW.4 
PW.3.1: Moved to PO.1.3 
 
 
PW.3.2: Moved to PW.4.4 
 
 
Reuse Existing, Well-
Secured Software When 
Feasible Instead of 
Duplicating Functionality 
(PW.4): Lower the costs 
of software 
development, expedite 
PW.4.1: Acquire and 
maintain well-secured 
software components (e.g., 
software libraries, modules, 
middleware, frameworks) 
from commercial, open-
source, and other third-
Example 1: Review and evaluate third-
party software components in the context 
of their expected use. If a component is to 
be used in a substantially different way in 
the future, perform the review and 
evaluation again with that new context in 
mind. 
BSAFSS: SM.2 
BSIMM: SFD2.1, SFD3.2, SR2.4, SR3.1, SE3.6 
CNCFSSCP: Securing Materials—Verification 
IDASOAR: 19 
IEC62443: SM-9, SM-10 
MSSDL: 6 
NISTCSF: ID.SC-2 


## Page 35

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
25 
Practices 
Tasks 
Notional Implementation Examples 
References 
software development, 
and decrease the 
likelihood of introducing 
additional security 
vulnerabilities into the 
software by reusing 
software modules and 
services that have 
already had their security 
posture checked. This is 
particularly important for 
software that 
implements security 
functionality, such as 
cryptographic modules 
and protocols. 
party developers for use by 
the organization’s software. 
Example 2: Determine secure 
configurations for software components, 
and make these available (e.g., as 
configuration-as-code) so developers can 
readily use the configurations. 
Example 3: Obtain provenance information 
(e.g., SBOM, source composition analysis, 
binary software composition analysis) for 
each software component, and analyze 
that information to better assess the risk 
that the component may introduce. 
Example 4: Establish one or more software 
repositories to host sanctioned and vetted 
open-source components. 
Example 5: Maintain a list of organization-
approved commercial software 
components and component versions 
along with their provenance data. 
Example 6: Designate which components 
must be included in software to be 
developed. 
Example 7: Implement processes to update 
deployed software components to newer 
versions, and retain older versions of 
software components until all transitions 
from those versions have been completed 
successfully. 
Example 8: If the integrity or provenance of 
acquired binaries cannot be confirmed, 
build binaries from source code after 
verifying the source code’s integrity and 
provenance. 
OWASPASVS: 1.1.6 
OWASPSAMM: SA1-A 
OWASPSCVS: 4 
SCSIC: Vendor Sourcing Integrity Controls 
SCTPC: MAINTAIN 
SP80053: CM-08, SA-04, SA-05, SA-10(06), SC-12, 
SR-03, SR-04 
SP800161: SR-13 
SP800181: K0039 
PW.4.2: Create and maintain 
well-secured software 
components in-house 
Example 1: Follow organization-established 
security practices for secure software 
development when creating and 
BSIMM: SFD1.1, SFD2.1, SFD3.2, SR1.1 
IDASOAR: 19 
OWASPASVS: 1.1.6 


## Page 36

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
26 
Practices 
Tasks 
Notional Implementation Examples 
References 
following SDLC processes to 
meet common internal 
software development 
needs that cannot be better 
met by third-party software 
components. 
maintaining the components. 
Example 2: Determine secure 
configurations for software components, 
and make these available (e.g., as 
configuration-as-code) so developers can 
readily use the configurations. 
Example 3: Maintain one or more software 
repositories for these components. 
Example 4: Designate which components 
must be included in software to be 
developed. 
Example 5: Implement processes to update 
deployed software components to newer 
versions, and maintain older versions of 
software components until all transitions 
from those versions have been completed 
successfully. 
SCTPC: MAINTAIN 
SP80053: CM-09, CM-11, SA-15, SA-17, SA-20 
SP800181: SP-DEV-001 
PW.4.3: Moved to PW.1.3 
 
 


## Page 37

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
27 
Practices 
Tasks 
Notional Implementation Examples 
References 
PW.4.4: Verify that acquired 
commercial, open-source, 
and all other third-party 
software components 
comply with the 
requirements, as defined by 
the organization, throughout 
their life cycles. 
Example 1: Regularly check whether there 
are publicly known vulnerabilities in the 
software modules and services that 
vendors have not yet remediated. 
Example 2: Build into the toolchain 
automatic detection of known 
vulnerabilities in software components. 
Example 3: Use existing results from 
commercial services for vetting the 
software modules and services. 
Example 4: Ensure that each software 
component is still actively maintained and 
has not reached end of life. This should 
include assurance that new vulnerabilities 
found in the software are being 
remediated and should extend to software 
that has been acquired as part of a merger 
or acquisition. 
Example 5: Determine a plan of action for 
each software component that is no longer 
being maintained or will not be available in 
the near future. 
Example 6: Confirm the integrity of 
software components through digital 
signatures or other mechanisms. 
Example 7: Review, analyze, and/or test 
code. See PW.7 and PW.8. 
Example 8: Regularly review all third-party 
libraries for ownership changes, and 
evaluate any impacts from a change in 
ownership. 
BSAFSS: SC.3-1, SM.2-1, SM.2-2, SM.2-3, TV.2, 
TV.3 
BSIMM: CP3.2, SR2.4, SR3.1, SR3.2, SE2.4, SE3.6 
CNCFSSCP: Securing Materials—Verification, 
Automation 
IDASOAR: 21 
IEC62443: SI-1, SM-9, SM-10, DM-1 
IR8397: 2.11 
MSSDL: 7 
NISTCSF: ID.SC-4, PR.DS-6 
NISTLABEL: 2.2.2.2 
OWASPASVS: 10, 14.2 
OWASPMASVS: 7.5 
OWASPSAMM: TA3-A, SR3-B 
OWASPSCVS: 4, 5, 6 
PCISSLC: 3.2, 3.4, 4.1 
SCAGILE: Tasks Requiring the Help of Security 
Experts 8 
SCFPSSD: Manage Security Risk Inherent in the 
Use of Third-Party Components 
SCSIC: Vendor Sourcing Integrity Controls, Peer 
Reviews and Security Testing 
SCTPC: MAINTAIN, ASSESS 
SP80053: CA-02, CA-05, CA-06, SA-09, SR-03, SR-
04, SR-04(03), SR-04(04) 
SP800160: 3.1.2, 3.3.8 
SP800161: SR-03, SR-04 
SP800181: SP-DEV-002; K0153, K0266; S0298 
PW.4.5: Moved to PW.4.1 
and PW.4.4 
 
 
Create Source Code by 
Adhering to Secure 
PW.5.1: Follow all secure 
coding practices that are 
Example 1: Validate all inputs, and validate 
and properly encode all outputs. 
BSAFSS: SC.2, SC.3, LO.1, EE.1 
BSIMM: SR3.3, CR1.4, CR3.5 


## Page 38

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
28 
Practices 
Tasks 
Notional Implementation Examples 
References 
Coding Practices (PW.5): 
Decrease the number of 
security vulnerabilities in 
the software, and reduce 
costs by minimizing 
vulnerabilities introduced 
during source code 
creation that meet or 
exceed organization-
defined vulnerability 
severity criteria. 
appropriate to the 
development languages and 
environment to meet the 
organization’s requirements. 
Example 2: Avoid using unsafe functions 
and calls. 
Example 3: Detect errors, and handle them 
gracefully. 
Example 4: Provide logging and tracing 
capabilities. 
Example 5: Use development 
environments with automated features 
that encourage or require the use of secure 
coding practices with just-in-time training-
in-place. 
Example 6: Follow procedures for manually 
ensuring compliance with secure coding 
practices when automated methods are 
insufficient or unavailable. 
Example 7: Use tools (e.g., linters, 
formatters) to standardize the style and 
formatting of the source code. 
Example 8: Check for other vulnerabilities 
that are common to the development 
languages and environment. 
Example 9: Have the developer review 
their own human-readable code to 
complement (not replace) code review 
performed by other people or tools. See 
PW.7. 
Example 10: When designing interfaces 
that accept input, use well-structured input 
formats that can be easily validated and 
sanitized. 
Example 11: Where appropriate, use 
formal methods and provers to validate the 
correctness of code. While particular 
attention should be given to high-risk code, 
other sections of code may also benefit 
IDASOAR: 2 
IEC62443: SI-1, SI-2 
ISO27034: 7.3.5 
MSSDL: 9 
OWASPASVS: 1.1.7, 1.5, 1.7, 5, 7 
OWASPMASVS: 7.6 
SCFPSSD: Establish Log Requirements and Audit 
Practices, Use Code Analysis Tools to Find 
Security Issues Early, Handle Data Safely, Handle 
Errors, Use Safe Functions Only 
SP80053: SA-15, SI-03, SI-10, SI-10(03) 
SP800181: SP-DEV-001; T0013, T0077, T0176; 
K0009, K0016, K0039, K0070, K0140, K0624; 
S0019, S0060, S0149, S0172, S0266; A0036, 
A0047 


## Page 39

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
29 
Practices 
Tasks 
Notional Implementation Examples 
References 
from these techniques while balancing cost 
and risk trade-offs. 
PW.5.2: Moved to PW.5.1 as 
example 
 
 
Configure the 
Compilation, Interpreter, 
and Build Processes to 
Improve Executable 
Security (PW.6): 
Decrease the number of 
security vulnerabilities in 
the software and reduce 
costs by eliminating 
vulnerabilities before 
testing occurs. 
PW.6.1: Use compiler, 
interpreter, and build tools 
that offer features to 
improve executable security. 
Example 1: Use up-to-date versions of 
compiler, interpreter, and build tools. 
Example 2: Follow change management 
processes when deploying or updating 
compiler, interpreter, and build tools, and 
audit all unexpected changes to tools. 
Example 3: Regularly validate the 
authenticity and integrity of compiler, 
interpreter, and build tools. See PO.3. 
BSAFSS: DE.2-1 
BSIMM: SE2.4 
CNCFSSCP: Securing Build Pipelines—
Verification, Automation 
IEC62443: SI-2 
MSSDL: 8 
SCAGILE: Operational Security Task 3 
SCFPSSD: Use Current Compiler and Toolchain 
Versions and Secure Compiler Options 
SCSIC: Vendor Software Development Integrity 
Controls 
SP80053: CM-09, SA-15 
PW.6.2: Determine which 
compiler, interpreter, and 
build tool features should be 
used and how each should 
be configured, then 
implement and use the 
approved configurations. 
Example 1: Enable compiler features that 
produce warnings for poorly secured code 
during the compilation process. 
Example 2: Implement the “clean build” 
concept, where all compiler warnings are 
treated as errors and eliminated except 
those determined to be false positives or 
irrelevant. 
Example 3: Perform all builds in a 
dedicated, highly controlled build 
environment. 
Example 4: Enable compiler features that 
randomize or obfuscate execution 
characteristics, such as memory location 
usage, that would otherwise be predictable 
and thus potentially exploitable. 
Example 5: Test to ensure that the features 
are working as expected and are not 
inadvertently causing any operational 
BSAFSS: DE.2-3, DE.2-4, DE.2-5 
BSIMM: SE2.4, SE3.2 
CNCFSSCP: Securing Build Pipelines—
Verification, Automation 
IEC62443: SI-2 
IR8397: 2.5 
MSSDL: 8 
OWASPASVS: 14.1, 14.2.1 
OWASPMASVS: 7.2 
PCISSLC: 3.2 
SCAGILE: Operational Security Task 8 
SCFPSSD: Use Current Compiler and Toolchain 
Versions and Secure Compiler Options 
SCSIC: Vendor Software Development Integrity 
Controls 
SP80053: CM-02, CM-09, SA-15, SC-38, SR-09 
SP800161: SR-09 
SP800181: K0039, K0070 


## Page 40

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
30 
Practices 
Tasks 
Notional Implementation Examples 
References 
issues or other problems. 
Example 6: Continuously verify that the 
approved configurations are being used. 
Example 7: Make the approved tool 
configurations available as configuration-
as-code so developers can readily use 
them. 
Review and/or Analyze 
Human-Readable Code 
to Identify 
Vulnerabilities and 
Verify Compliance with 
Security Requirements 
(PW.7): Help identify 
vulnerabilities so that 
they can be corrected 
before the software is 
released to prevent 
exploitation. Using 
automated methods 
lowers the effort and 
resources needed to 
detect vulnerabilities. 
Human-readable code 
includes source code, 
scripts, and any other 
form of code that an 
organization deems 
human-readable. 
PW.7.1: Determine whether 
code review (a person looks 
directly at the code to find 
issues) and/or code analysis 
(tools are used to find issues 
in code, either in a fully 
automated way or in 
conjunction with a person) 
should be used, as defined 
by the organization. 
Example 1: Follow the organization’s 
policies or guidelines for when code review 
should be performed and how it should be 
conducted. This may include third-party 
code and reusable code modules written 
in-house. 
Example 2: Follow the organization’s 
policies or guidelines for when code 
analysis should be performed and how it 
should be conducted. 
Example 3: Choose code review and/or 
analysis methods based on the stage of the 
software. 
BSIMM: CR1.5 
IEC62443: SM-5, SI-1, SVV-1 
NISTLABEL: 2.2.2.2 
SCSIC: Peer Reviews and Security Testing 
SP80053: CA-02, CM-09, RA-05, SA-11 
SP800181: SP-DEV-002; K0013, K0039, K0070, 
K0153, K0165; S0174 
PW.7.2: Perform the code 
review and/or code analysis 
based on the organization’s 
secure coding standards, 
and record and triage all 
discovered issues and 
recommended remediations 
in the development team’s 
workflow or issue tracking 
system. 
Example 1: Perform peer review of code, 
and review any existing code review, 
analysis, or testing results as part of the 
peer review. 
Example 2: Use expert reviewers to check 
code for backdoors and other malicious 
content. 
Example 3: Use peer reviewing tools that 
facilitate the peer review process, and 
document all discussions and other 
feedback. 
Example 4: Use a static analysis tool to 
automatically check code for vulnerabilities 
and compliance with the organization’s 
secure coding standards with a human 
BSAFSS: TV.2, PD.1-4 
BSIMM: CR1.2, CR1.4, CR1.6, CR2.6, CR2.7, 
CR3.4, CR3.5 
IDASOAR: 3, 4, 5, 14, 15, 48 
IEC62443: SI-1, SVV-1, SVV-2 
IR8397: 2.3, 2.4 
ISO27034: 7.3.6 
MSSDL: 9, 10 
NISTLABEL: 2.2.2.2 
OWASPASVS: 1.1.7, 10 
OWASPMASVS: 7.5 
OWASPSAMM: IR1-B, IR2-A, IR2-B, IR3-A 
PCISSLC: 3.2, 4.1 
SCAGILE: Operational Security Tasks 4, 7; Tasks 
Requiring the Help of Security Experts 10 


## Page 41

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
31 
Practices 
Tasks 
Notional Implementation Examples 
References 
reviewing the issues reported by the tool 
and remediating them as necessary. 
Example 5: Use review checklists to verify 
that the code complies with the 
requirements. 
Example 6: Use automated tools to identify 
and remediate documented and verified 
unsafe software practices on a continuous 
basis as human-readable code is checked 
into the code repository. 
Example 7: Identify and document the root 
causes of discovered issues. 
Example 8: Document lessons learned from 
code review and analysis in a wiki that 
developers can access and search. 
SCFPSSD: Use Code Analysis Tools to Find 
Security Issues Early, Use Static Analysis Security 
Testing Tools, Perform Manual Verification of 
Security Features/Mitigations 
SCSIC: Peer Reviews and Security Testing 
SP80053: CA-02, CM-09, RA-05, SA-11, SA-11(01), 
SA-11(04), SA-15, SA-15(07), SI-02 
SP800161: CA-02 
SP800181: SP-DEV-001, SP-DEV-002; T0013, 
T0111, T0176, T0267, T0516; K0009, K0039, 
K0070, K0140, K0624; S0019, S0060, S0078, 
S0137, S0149, S0167, S0174, S0242, S0266; 
A0007, A0015, A0036, A0044, A0047 
Test Executable Code to 
Identify Vulnerabilities 
and Verify Compliance 
with Security 
Requirements (PW.8): 
Help identify 
vulnerabilities so that 
they can be corrected 
before the software is 
released in order to 
prevent exploitation. 
Using automated 
methods lowers the 
effort and resources 
needed to detect 
vulnerabilities and 
improves traceability and 
repeatability. Executable 
code includes binaries, 
directly executed 
bytecode and source 
PW.8.1: Determine whether 
executable code testing 
should be performed to find 
vulnerabilities not identified 
by previous reviews, 
analysis, or testing and, if so, 
which types of testing 
should be used. 
Example 1: Follow the organization’s 
policies or guidelines for when code testing 
should be performed and how it should be 
conducted (e.g., within a sandboxed 
environment). This may include third-party 
executable code and reusable executable 
code modules written in-house. 
Example 2: Choose testing methods based 
on the stage of the software. 
BSAFSS: TV.3 
BSIMM: PT2.3 
IEC62443: SVV-1, SVV-2, SVV-3, SVV-4, SVV-5 
NISTLABEL: 2.2.2.2 
SCSIC: Peer Reviews and Security Testing 
SP80053: RA-05, SA-11, SA-15 
SP800181: SP-DEV-001, SP-DEV-002; T0456; 
K0013, K0039, K0070, K0153, K0165, K0342, 
K0367, K0536, K0624; S0001, S0015, S0026, 
S0061, S0083, S0112, S0135 
PW.8.2: Scope the testing, 
design the tests, perform 
the testing, and document 
the results, including 
recording and triaging all 
discovered issues and 
recommended remediations 
in the development team’s 
workflow or issue tracking 
system. 
Example 1: Perform robust functional 
testing of security features, including 
failure path testing. 
Example 2: Integrate dynamic vulnerability 
testing into the project’s automated test 
suite. 
Example 3: Incorporate tests for previously 
reported vulnerabilities into the project’s 
test suite to ensure that errors are not 
reintroduced. 
BSAFSS: TV.3, TV.5, PD.1-4 
BSIMM: ST1.1, ST1.3, ST1.4, ST2.4, ST2.5, ST2.6, 
ST3.3, ST3.4, ST3.5, ST3.6, PT1.1, PT1.2, PT1.3, 
PT3.1 
IDASOAR: 7, 8, 10, 11, 38, 39, 43, 44, 48, 55, 56, 
57 
IEC62443: SM-5, SM-13, SI-1, SVV-1, SVV-2, SVV-
3, SVV-4, SVV-5 
IR8397: 2.6, 2.7, 2.8, 2.9, 2.10, 2.11 
ISO27034: 7.3.6 


## Page 42

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
32 
Practices 
Tasks 
Notional Implementation Examples 
References 
code, and any other form 
of code that an 
organization deems 
executable. 
Example 4: Take into consideration the 
infrastructures and technology stacks that 
the software will be used with in 
production when developing test plans. 
Example 5: Use fuzz testing tools to find 
issues with input handling. 
Example 6: If resources are available, use 
penetration testing to simulate how an 
attacker might attempt to compromise the 
software in high-risk scenarios. 
Example 7: Identify and record the root 
causes of discovered issues. 
Example 8: Document lessons learned from 
code testing in a wiki that developers can 
access and search. 
Example 9: Use source code, design 
records, and other resources when 
developing test plans. 
Example 10: Identify third-party 
dependencies, and conduct robust tests to 
exercise the functionality that uses these 
dependencies. 
MSSDL: 10, 11 
NISTLABEL: 2.2.2.2 
OWASPMASVS: 7.5 
OWASPSAMM: ST1-A, ST1-B, ST2-A, ST2-B, ST3-A 
PCISSLC: 4.1 
SCAGILE: Operational Security Tasks 10, 11; Tasks 
Requiring the Help of Security Experts 4, 5, 6, 7 
SCFPSSD: Perform Dynamic Analysis Security 
Testing, Fuzz Parsers, Network Vulnerability 
Scanning, Perform Automated Functional Testing 
of Security Features/Mitigations, Perform 
Penetration Testing 
SCSIC: Peer Reviews and Security Testing 
SP80053: CA-02, CM-03, CM-09, RA-05, RA-
05(03), SA-11, SA-11(05), SA-11(08), SA-15, SA-
15(07), SI-02 
SP800161: CA-02, CM-03 
SP800181: SP-DEV-001, SP-DEV-002; T0013, 
T0028, T0169, T0176, T0253, T0266, T0456, 
T0516; K0009, K0039, K0070, K0272, K0339, 
K0342, K0362, K0536, K0624; S0001, S0015, 
S0046, S0051, S0078, S0081, S0083, S0135, 
S0137, S0167, S0242; A0015 


## Page 43

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
33 
Practices 
Tasks 
Notional Implementation Examples 
References 
Configure Software to 
Have Secure Settings by 
Default (PW.9): Help 
improve the security of 
the software at the time 
of installation to reduce 
the likelihood of the 
software being deployed 
with weak security 
settings, putting it at 
greater risk of 
compromise. 
PW.9.1: Define a secure 
baseline by determining 
how to configure each 
setting that has an effect on 
security or a security-related 
setting so that the default 
settings are secure and do 
not weaken the security 
functions provided by the 
platform, network 
infrastructure, or services. 
Example 1: Conduct testing to ensure that 
the settings, including the default settings, 
are working as expected and are not 
inadvertently causing any security 
weaknesses, operational issues, or other 
problems. 
Example 2: Prohibit the use of default 
passwords or hard-coded secrets and 
protection mechanisms. 
Example 3: Make available a robust range 
of settings with secure default values that 
enable software administrators to control 
logging capabilities (e.g., changes to 
configuration, security events, safety 
events) and how long log entries are 
retained. 
BSAFSS: CF.1 
BSIMM: SE2.2 
IDASOAR: 23 
IEC62443: SD-4, SVV-1, SG-1 
ISO27034: 7.3.5 
SCAGILE: Tasks Requiring the Help of Security 
Experts 12 
SCSIC: Vendor Software Delivery Integrity 
Controls, Vendor Software Development 
Integrity Controls 
SP80053: CM-02, CM-06, CM-09 
SP800181: SP-DEV-002; K0009, K0039, K0073, 
K0153, K0165, K0275, K0531; S0167 
PW.9.2: Implement the 
default settings (or groups of 
default settings, if 
applicable), and document 
each setting for software 
administrators. 
Example 1: Verify that the approved 
configuration is in place for the software. 
Example 2: Document each setting’s 
purpose, options, default value, security 
relevance, potential operational impact, 
and relationships with other settings. 
Example 3: Use authoritative 
programmatic technical mechanisms to 
record how each setting can be 
implemented and assessed by software 
administrators. 
Example 4: Store the default configuration 
in a usable format and follow change 
control practices for modifying it (e.g., 
configuration as code). 
BSAFSS: CF.1 
BSIMM: SE2.2 
IDASOAR: 23 
IEC62443: SG-3 
OWASPSAMM: OE1-A 
PCISSLC: 8.1, 8.2 
SCAGILE: Tasks Requiring the Help of Security 
Experts 12 
SCFPSSD: Verify Secure Configurations and Use 
of Platform Mitigation 
SCSIC: Vendor Software Delivery Integrity 
Controls, Vendor Software Development 
Integrity Controls 
SP80053: AC-02, AC-03, CM-02, CM-06, SA-05, 
SA-08, SA-08(23) 
SP800161: CM-02, CM-06 
SP800181: SP-DEV-001; K0009, K0039, K0073, 
K0153, K0165, K0275, K0531 


## Page 44

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
34 
Practices 
Tasks 
Notional Implementation Examples 
References 
Respond to Vulnerabilities (RV) 
Identify and Confirm 
Vulnerabilities on an 
Ongoing Basis (RV.1): 
Help ensure that 
vulnerabilities are 
identified more quickly 
so that they can be 
remediated more quickly 
in accordance with risk, 
reducing the window of 
opportunity for 
attackers. 
RV.1.1: Gather information 
from software acquirers, 
users, and public sources on 
potential vulnerabilities in 
the software and third-party 
components that the 
software uses, and 
investigate all credible 
reports. 
Example 1: Monitor vulnerability 
databases9
9 An example is the National Vulnerability Database (NVD) (https://nvd.nist.gov/). 
, security mailing lists, and other 
sources of vulnerability reports through 
manual or automated means. 
Example 2: Use threat intelligence sources 
to better understand how vulnerabilities in 
general are being exploited. 
Example 3: Automatically review 
provenance and software composition data 
for all software components to identify any 
new vulnerabilities they have. 
BSAFSS: VM.1-3, VM.3 
BSIMM: AM1.5, CMVM1.2, CMVM2.1, 
CMVM3.4, CMVM3.7 
CNCFSSCP: Securing Materials—Verification 
IEC62443: DM-1, DM-2, DM-3 
[ISO29147]: 6.2.1, 6.2.2, 6.2.4, 6.3, 6.5 
[ISO30111]: 7.1.3 
OWASPSAMM: IM1-A, IM2-B, EH1-B 
OWASPSCVS: 4 
PCISSLC: 3.4, 4.1, 9.1 
SCAGILE: Operational Security Task 5 
SCFPSSD: Vulnerability Response and Disclosure 
SCTPC: MONITOR1 
SP80053: RA-05, SA-10, SI-05, SR-03, SR-04 
SP800161: SR-04 
SP800181: K0009, K0038, K0040, K0070, K0161, 
K0362; S0078 
RV.1.2: Review, analyze, 
and/or test the software’s 
code and its default and 
other common 
configurations to identify or 
confirm the presence of 
previously undetected 
vulnerabilities. 
Example 1: Configure the toolchain to 
perform automated code analysis and 
testing on a regular or continuous basis for 
all supported releases. 
Example 2: See PW.7 and PW.8. 
Example 3: Monitor customer issues to 
determine whether default configurations 
should be updated and whether alerts 
should be added to the software to warn 
customers about insecure configurations. 
BSAFSS: VM.1-2, VM.2-1 
BSIMM: CMVM3.1 
IEC62443: SI-1, SVV-2, SVV-3, SVV-4, DM-1, DM-2 
ISO27034: 7.3.6 
ISO29147: 6.4 
ISO30111: 7.1.4 
PCISSLC: 3.4, 4.1 
SCAGILE: Operational Security Tasks 10, 11 
SP80053: CM-06, RA-05, SA-11, SI-07 
SP800181: SP-DEV-002; K0009, K0039, K0153 
RV.1.3: Have a policy that 
addresses vulnerability 
disclosure and remediation, 
and implement the roles, 
responsibilities, and 
processes needed to 
Example 1: Establish a vulnerability 
disclosure program, and make it easy for 
security researchers to learn about the 
program and report possible 
vulnerabilities. 
BSAFSS: VM.1-1, VM.2 
BSIMM: CMVM1.1, CMVM2.1, CMVM3.3, 
CMVM3.7 
IEC62443: DM-1, DM-2, DM-3, DM-4, DM-5 
ISO29147: All 
ISO30111: All 
 


## Page 45

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
35 
Practices 
Tasks 
Notional Implementation Examples 
References 
support that policy. 
Example 2: Have a Product Security 
Incident Response Team (PSIRT) and 
processes in place to handle the responses 
to vulnerability reports and incidents, 
including communications plans for all 
stakeholders. 
Example 3: Have a security response 
playbook to handle a generic reported 
vulnerability, a report of zero days, a 
vulnerability being exploited in the wild, 
and a major ongoing incident involving 
multiple parties and open-source software 
components. 
Example 4: Periodically conduct exercises 
of the product security incident response 
processes. 
MSSDL: 12 
NISTLABEL: 2.2.2.3 
OWASPMASVS: 1.11 
OWASPSAMM: IM1-A, IM1-B, IM2-A, IM2-B 
PCISSLC: 9.2, 9.3 
SCFPSSD: Vulnerability Response and Disclosure 
SP80053: AC-02, AC-03, CM-09, IR-01, IR-08, RA-
05, RA-05(11), SA-15, SA-15(10) 
SP800160: 3.3.8 
SP800181: K0041, K0042, K0151, K0292, K0317; 
S0054; A0025 
[SP800216]: All 
Assess, Prioritize, and 
Remediate 
Vulnerabilities (RV.2): 
Help ensure that 
vulnerabilities are 
remediated in 
accordance with risk to 
reduce the window of 
opportunity for 
attackers. 
RV.2.1: Analyze each 
vulnerability to gather 
sufficient information about 
risk and plan its remediation 
or other risk response. 
Example 1: Use existing issue tracking 
software to record each vulnerability. 
Example 2: Perform risk calculations for 
each vulnerability based on estimates of its 
exploitability, the potential impact if 
exploited, and any other relevant 
characteristics. 
BSAFSS: VM.2 
BSIMM: CMVM1.2, CMVM2.2 
IEC62443: DM-2, DM-3 
ISO30111: 7.1.4 
NISTLABEL: 2.2.2.2 
PCISSLC: 3.4, 4.2 
SCAGILE: Operational Security Task 1, Tasks 
Requiring the Help of Security Experts 10 
SP80053: CM-03, CM-04, RA-05, RA-05(04), SA-
10, SA-15(07) 
SP800160: 3.3.8 
SP800161: CM-03 
SP800181: K0009, K0039, K0070, K0161, K0165; 
S0078 


## Page 46

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
36 
Practices 
Tasks 
Notional Implementation Examples 
References 
RV.2.2: Plan and implement 
risk responses for 
vulnerabilities. 
Example 1: Make a risk-based decision as 
to whether each vulnerability will be 
remediated or if the risk will be addressed 
through other means (e.g., risk acceptance, 
risk transference), and prioritize any 
actions to be taken. 
Example 2: If a remediation for a 
vulnerability is not yet available, determine 
how the vulnerability can be temporarily 
mitigated until the permanent solution is 
available, and add that temporary 
mitigation to the plan. 
Example 3: Develop and release security 
advisories that provide the necessary 
information to software acquirers, 
including descriptions of what the 
vulnerabilities are, how to find instances of 
the vulnerable software, and how to 
address them (e.g., where to get patches 
and what the patches change in the 
software, what configuration settings may 
need to be changed, how temporary 
workarounds could be implemented). 
Example 4: Deliver remediations to 
acquirers via an automated and trusted 
delivery mechanism. A single remediation 
could address multiple vulnerabilities. 
Example 5: Update and periodically review 
records of design decisions, risk responses, 
and approved exceptions as needed. See 
PW.1.2. 
BSAFSS: VM.1-1, VM-2 
BSIMM: CMVM2.1 
IEC62443: DM-4 
ISO30111: 7.1.4, 7.1.5 
NISTLABEL: 2.2.2.2 
PCISSLC: 4.1, 4.2, 10.1 
SCAGILE: Operational Security Task 2 
SCFPSSD: Fix the Vulnerability, Identify 
Mitigating Factors or Workarounds 
SCTPC: MITIGATE 
SP80053: CM-03, CM-04, CM-05, CM-06, SA-05, 
SA-10, SA-11, SA-15, SA-15(07) 
SP800160: 3.3.8 
SP800161: CM-03, CM-06 
SP800181: T0163, T0229, T0264; K0009, K0070 
Analyze Vulnerabilities 
to Identify Their Root 
Causes (RV.3): Help 
reduce the frequency of 
RV.3.1: Analyze identified 
vulnerabilities to determine 
their root causes. 
Example 1: Record the root cause of 
discovered issues. 
Example 2: Record lessons learned through 
root cause analysis in a wiki that 
BSAFSS: VM.2-1 
BSIMM: CMVM3.1, CMVM3.2 
IEC62443: DM-3 
ISO30111: 7.1.4 


## Page 47

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
37 
Practices 
Tasks 
Notional Implementation Examples 
References 
vulnerabilities in the 
future. 
developers can access and search. 
OWASPSAMM: IM3-A 
PCISSLC: 4.2 
SCFPSSD: Secure Development Lifecycle 
Feedback 
SP80053: RA-05, SA-11, SA-11(02) 
SP800181: T0047, K0009, K0039, K0070, K0343 
RV.3.2: Analyze the root 
causes over time to identify 
patterns, such as a particular 
secure coding practice not 
being followed consistently. 
Example 1: Record lessons learned through 
root cause analysis in a wiki that 
developers can access and search. 
Example 2: Add mechanisms to the 
toolchain to automatically detect future 
instances of the root cause. 
Example 3: Update manual processes to 
detect future instances of the root cause. 
BSAFSS: VM.2-1, PD.1-3 
BSIMM: CP3.3, CMVM3.2 
IEC62443: DM-4 
ISO30111: 7.1.7 
OWASPSAMM: IM3-B 
PCISSLC: 2.6, 4.2 
SCFPSSD: Secure Development Lifecycle 
Feedback 
SP80053: CA-07, CA-07(03), RA-05, RA-05(06), 
RA-05(08) 
SP800160: 3.3.8 
SP800181: T0111, K0009, K0039, K0070, K0343 
RV.3.3: Review software for 
similar vulnerabilities to 
eradicate a class of 
vulnerabilities and 
proactively remediate them 
rather than waiting for 
external reports. 
Example 1: See PW.7 and PW.8. 
BSAFSS: VM.2 
BSIMM: CR3.3, CMVM3.1 
IEC62443: SI-1, DM-3, DM-4 
ISO30111: 7.1.4 
PCISSLC: 4.2 
SP80053: RA-05, RA-05(02), RA-05(06), RA-
05(10), SA-11, SI-02, SI-02(07) 
SP800181: SP-DEV-001, SP-DEV-002; K0009, 
K0039, K0070 
RV.3.4: Review the SDLC 
process, and update it if 
appropriate to prevent (or 
reduce the likelihood of) the 
root cause recurring in 
updates to the software or 
in new software that is 
created. 
Example 1: Record lessons learned through 
root cause analysis in a wiki that 
developers can access and search. 
Example 2: Plan and implement changes to 
the appropriate SDLC practices. 
BSAFSS: PD.1-3 
BSIMM: CP3.3, CMVM3.2 
IEC62443: DM-6 
ISO30111: 7.1.7 
MSSDL: 2 
PCISSLC: 2.6, 4.2 
SCFPSSD: Secure Development Lifecycle 
Feedback 
SP80053: AU-02, RA-01, SA-03, SA-15 


## Page 48

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
38 
Practices 
Tasks 
Notional Implementation Examples 
References 
SP800181: K0009, K0039, K0070 
 
323 
 
324 


## Page 49

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
39 
325 
326 
327 
328 
329 
330 
331 
332 
333 
334 
335 
336 
337 
338 
339 
340 
341 
342 
343 
344 
345 
346 
347 
348 
349 
350 
351 
352 
353 
354 
355 
356 
357 
358 
359 
360 
361 
362 
363 
364 
365 
366 
367 
References 
[BSAFSS] 
BSA (2020) The BSA Framework for Secure Software: A New Approach to 
Securing the Software Lifecycle, Version 1.1. Available at 
https://www.bsa.org/files/reports/bsa_framework_secure_software_update
_2020.pdf 
[BSIMM] 
Migues S, Erlikhman E, Ewers J, Nassery K (2021) BSIMM12 2021 Foundations 
Report. Latest version available at 
https://www.blackduck.com/resources/analyst-reports/bsimm.html   
[CNCFSSCP] 
Cloud Native Computing Foundation (2021) Software Supply Chain Best 
Practices. Latest version available at https://github.com/cncf/tag-
security/blob/93450ff2a67d63562d56fdc9f336965bf1615863/community/w
orking-groups/supply-chain-security/supply-chain-security-paper-
v2/SSCBPv2.md  
[EO14306] 
Executive Order 14306 (2025) Sustaining Select Efforts To Strengthen the 
Nation’s Cybersecurity and Amending Executive Order 13694 and Executive 
Order 14144. (The White House, Washington, DC), DCPD-202500669, June 6, 
2025. https://www.govinfo.gov/app/details/DCPD-202500669 
[IDASOAR] 
Hong Fong EK, Wheeler D, Henninger A (2016) State-of-the-Art Resources 
(SOAR) for Software Vulnerability Detection, Test, and Evaluation 2016. 
(Institute for Defense Analyses [IDA], Alexandria, VA), IDA Paper P-8005. 
Available at https://www.ida.org/research-and-
publications/publications/all/s/st/stateoftheart-resources-soar-for-software-
vulnerability-detection-test-and-evaluation-2016  
[IEC62443] 
International Electrotechnical Commission (IEC), Security for industrial 
automation and control systems – Part 4-1: Secure product development 
lifecycle requirements, IEC 62443-4-1, 2018. Available at 
https://webstore.iec.ch/publication/33615  
[IR7692] 
Waltermire DA, Scarfone KA, Casipe M (2011) Specification for the Open 
Checklist Interactive Language (OCIL) Version 2.0. (National Institute of 
Standards and Technology, Gaithersburg, MD), NIST Interagency or Internal 
Report (IR) NIST IR 7692. https://doi.org/10.6028/NIST.IR.7692  
[IR7864] 
LeMay E, Scarfone KA, Mell PM (2012) The Common Misuse Scoring System 
(CMSS): Metrics for Software Feature Misuse Vulnerabilities. (National 
Institute of Standards and Technology, Gaithersburg, MD), NIST Interagency 
or Internal Report (IR) NIST IR 7864. https://doi.org/10.6028/NIST.IR.7864  
[IR8397] 
Black P, Guttman B, Okun V (2021) Guidelines on Minimum Standards for 
Developer Verification of Software. (National Institute of Standards and 
Technology, Gaithersburg, MD), NIST Interagency or Internal Report (IR) NIST 
IR 8397. https://doi.org/10.6028/NIST.IR.8397  
[ISO27034] 
International Organization for Standardization (ISO)/International 
Electrotechnical Commission (IEC), Information technology – Security 
techniques – Application security – Part 1: Overview and concepts, ISO/IEC 
27034-1:2011, 2011. Available at https://www.iso.org/standard/44378.html  


## Page 50

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
40 
368 
369 
370 
371 
372 
373 
374 
375 
376 
377 
378 
379 
380 
381 
382 
383 
384 
385 
386 
387 
388 
389 
390 
391 
392 
393 
394 
395 
396 
397 
398 
399 
400 
401 
402 
403 
404 
405 
406 
407 
408 
409 
410 
[ISO29147] 
International Organization for Standardization (ISO)/International 
Electrotechnical Commission (IEC), Information technology – Security 
techniques – Vulnerability disclosure, ISO/IEC 29147:2018, 2018. Available at 
https://www.iso.org/standard/72311.html  
[ISO30111] 
International Organization for Standardization (ISO)/International 
Electrotechnical Commission (IEC), Information technology – Security 
techniques – Vulnerability handling processes, ISO/IEC 30111:2019, 2019. 
Available at https://www.iso.org/standard/69725.html  
[MSSDL] 
Microsoft (2021) Security Development Lifecycle. Available at 
https://www.microsoft.com/en-us/securityengineering/sdl/  
[NISTCSF] 
National Institute of Standards and Technology (2018) Framework for 
Improving Critical Infrastructure Cybersecurity, Version 1.1. (National 
Institute of Standards and Technology, Gaithersburg, MD). 
https://doi.org/10.6028/NIST.CSWP.04162018  
[NISTCSF20] 
National Institute of Standards and Technology (2024) The NIST 
Cybersecurity Framework (CSF) 2.0. (National Institute of Standards and 
Technology, Gaithersburg, MD). https://doi.org/10.6028/NIST.CSWP.29  
[NISTLABEL] 
Ogata M, Haney J, Merkel W, Phelps A (2022) Recommended Criteria for 
Cybersecurity Labeling of Consumer Software. (National Institute of 
Standards and Technology, Gaithersburg, MD). Available at 
https://www.nist.gov/itl/executive-order-improving-nations-cybersecurity  
[NTIASBOM] 
National Telecommunications and Information Administration (NTIA) (2021) 
The Minimum Elements For a Software Bill of Materials (SBOM). Available at 
https://www.ntia.doc.gov/report/2021/minimum-elements-software-bill-
materials-sbom  
[OWASPASVS] 
Open Web Application Security Project (2021) OWASP Application Security 
Verification Standard 4.0.3. Available at https://github.com/OWASP/ASVS  
[OWASPMASVS] Open Web Application Security Project (2021) OWASP Mobile Application 
Security Verification Standard, Version 1.4.2. Available at 
https://github.com/OWASP/owasp-masvs/releases  
[OWASPSAMM] 
Open Web Application Security Project (2017) Software Assurance Maturity 
Model Version 1.5. Available at 
https://www.owasp.org/index.php/OWASP_SAMM_Project  
[OWASPSCVS] 
Open Web Application Security Project (2020) OWASP Software Component 
Verification Standard, Version 1.0. Available at 
https://github.com/OWASP/Software-Component-Verification-Standard 
[PCISSLC] 
Payment Card Industry (PCI) Security Standards Council (2021) Secure 
Software Lifecycle (Secure SLC) Requirements and Assessment Procedures 
Version 1.1. Available at 
https://www.pcisecuritystandards.org/document_library?category=sware_se
c#results  
[SCAGILE] 
Software Assurance Forum for Excellence in Code (2012) Practical Security 
Stories and Security Tasks for Agile Development Environments. Available at 


## Page 51

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
41 
411 
412 
413 
414 
415 
416 
417 
418 
419 
420 
421 
422 
423 
424 
425 
426 
427 
428 
429 
430 
431 
432 
433 
434 
435 
436 
437 
438 
439 
440 
441 
442 
443 
444 
445 
446 
447 
448 
449 
450 
451 
452 
453 
http://www.safecode.org/publication/SAFECode_Agile_Dev_Security0712.pd
f  
[SCFPSSD] 
Software Assurance Forum for Excellence in Code (2018) Fundamental 
Practices for Secure Software Development: Essential Elements of a Secure 
Development Lifecycle Program, Third Edition. Available at 
https://safecode.org/wp-
content/uploads/2018/03/SAFECode_Fundamental_Practices_for_Secure_So
ftware_Development_March_2018.pdf  
[SCSIC] 
Software Assurance Forum for Excellence in Code (2010) Software Integrity 
Controls: An Assurance-Based Approach to Minimizing Risks in the Software 
Supply Chain. Available at 
http://www.safecode.org/publication/SAFECode_Software_Integrity_Control
s0610.pdf  
[SCTPC] 
Software Assurance Forum for Excellence in Code (2017) Managing Security 
Risks Inherent in the Use of Third-Party Components. Available at 
https://www.safecode.org/wp-
content/uploads/2017/05/SAFECode_TPC_Whitepaper.pdf  
[SCTTM] 
Software Assurance Forum for Excellence in Code (2017) Tactical Threat 
Modeling. Available at https://www.safecode.org/wp-
content/uploads/2017/05/SAFECode_TM_Whitepaper.pdf  
[SP80053] 
The National Institute of Standards and Technology (2025) Security and 
Privacy Controls for Information Systems and Organizations. (National 
Institute of Standards and Technology, Gaithersburg, MD), NIST Special 
Publication (SP) NIST SP 800-53 Release 5.2.0. Includes updates as of August 
27, 2025. Available at 
https://csrc.nist.gov/projects/cprt/catalog#/cprt/framework/version/SP_800
_53_5_2_0/home  
[SP800160] 
Ross R, McEvilley M, Oren J (2016) Systems Security Engineering: 
Considerations for a Multidisciplinary Approach in the Engineering of 
Trustworthy Secure Systems. (National Institute of Standards and 
Technology, Gaithersburg, MD), NIST Special Publication (SP) NIST SP 800-
160v1. Includes updates as of March 21, 2018. 
https://doi.org/10.6028/NIST.SP.800-160v1  
[SP800161] 
Boyens J, Smith A, Bartol N, Winkler K, Holbrook A, Fallon M (2022) 
Cybersecurity Supply Chain Risk Management Practices for Systems and 
Organizations. (National Institute of Standards and Technology, 
Gaithersburg, MD), NIST Special Publication (SP) NIST SP 800-161r1-upd1. 
https://doi.org/10.6028/NIST.SP.800-161r1-upd1  
[SP800181] 
Newhouse W, Keith S, Scribner B, Witte G (2017) National Initiative for 
Cybersecurity Education (NICE) Cybersecurity Workforce Framework. 
(National Institute of Standards and Technology, Gaithersburg, MD), NIST 
Special Publication (SP) NIST SP 800-181. 
https://doi.org/10.6028/NIST.SP.800-181  


## Page 52

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
42 
454 
455 
456 
457 
[SP800216] 
Schaffer K, Mell P, Trinh H, Van Wyk I (2023) Recommendations for Federal 
Vulnerability Disclosure Guidelines. (National Institute of Standards and 
Technology, Gaithersburg, MD), NIST Special Publication (SP) NIST SP 800-
216. https://doi.org/10.6028/NIST.SP.800-216    


## Page 53

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
43 
458
459
460
461
462
463
464
465
466
467
468
469
470
471
472
473
474
475
476
477
478
479
480
481
482
483
484
485
486
487
488
489
490
491
492
493
494
495
Appendix A. List of Symbols, Abbreviations, and Acronyms 
 
Selected acronyms and abbreviations used in this document are defined below. 
 
BSIMM 
 
Building Security In Maturity Model 
 
CISQ 
 
Consortium for Information & Software Quality 
 
CNCF 
 
Cloud Native Computing Foundation 
 
COTS 
 
Commercial-Off-the-Shelf 
 
CPS 
 
Cyber-Physical System 
 
DevOps 
 
Development and Operations 
 
EO 
 
Executive Order 
 
GOTS 
 
Government-Off-the-Shelf 
 
GSA 
 
General Services Administration 
 
ICS 
 
Industrial Control System 
 
IDA 
 
Institute for Defense Analyses 
 
IEC 
 
International Electrotechnical Commission 
 
IoT 
 
Internet of Things 
 
IR 
 
Interagency or Internal Report 
 
ISO 
 
International Organization for Standardization 
 
ISPAB 
 
Information Security and Privacy Advisory Board 
 
IT 
 
Information Technology 
 
ITL 
 
Information Technology Laboratory 
 


## Page 54

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
44 
496 
497 
498 
499 
500 
501 
502 
503 
504 
505 
506 
507 
508 
509 
510 
511 
512 
513 
514 
515 
516 
517 
518 
519 
520 
521 
522 
523 
524 
525 
526 
527 
528 
529 
530 
531 
532 
533 
KPI 
Key Performance Indicator 
KRI 
Key Risk Indicator 
MITA 
Medical Imaging & Technology Alliance 
NAVSEA 
Naval Sea Systems Command 
NICE 
National Initiative for Cybersecurity Education 
NIST 
National Institute of Standards and Technology 
NTIA 
National Telecommunications and Information Administration 
OLIR 
National Online Informative References Program 
OWASP 
Open Web Application Security Project 
PCI 
Payment Card Industry 
PSIRT 
Product Security Incident Response Team 
SAFECode 
Software Assurance Forum for Excellence in Code 
SAMM 
Software Assurance Maturity Model 
SBOM 
Software Bill of Materials 
SDL 
[Microsoft] Security Development Lifecycle 
SDLC 
Software Development Life Cycle 
SEI 
Software Engineering Institute 
SLC 
Software Lifecycle 
SOAR 
State-of-the-Art Resources 


## Page 55

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
45 
53
53
53
SSDF 
4 
Secure Software Development Framework 
5 
 
6 


## Page 56

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
46 
537 
538 
539 
540 
541 
542 
543 
544 
545 
546 
547 
548 
549 
550 
551 
552 
553 
554 
555 
556 
557 
558 
559 
560 
561 
562 
563 
564 
565 
566 
567 
568 
Appendix B. Change Log 
This appendix summarizes the most noteworthy changes made to the SSDF since the original 
SSDF published in April 2020.  
(DRAFT) Version 1.2 (published December 2025)  
• Practices  
o Added PO.6 and PS.4  
• Tasks 
o Updated wording for RV.1.2 and RV.3.3 
• Notional Implementation Examples 
o PO.1.2: Updated wording for Example 1 
o PO.2.1: Updated wording in Example 3 
o PO.2.3: Updated wording in Example 1 
o PW.1.1: Added Example 5 
o PW.1.3: Added Example 4 and Example 5 
o PW.4.4: Updated wording for Example 1 and Example 4; added Example 8 
o PW.5.1: Added Example 10 and Example 11 
o PW.8.2: Updated wording for Example 1; added Example 10 
o PW.9.1: Added Example 2 and Example 3 
o RV.1.2: Added Example 3 
o RV.2.2: Updated wording for Example 2 and Example 5 
• References 
o Updated references to SP 800-53 and SP 800-161 throughout the table 
o Removed EO14028 
• Editorial 
o Minor editorial changes throughout the document 
• Removed the prior version’s Appendix A “The SSDF and Executive Order 14028” 
 
Version 1.1 (published February 2022) 
• Tasks 
o Deleted PW.4.5 (merged into PW.4.4) 
• Notional Implementation Examples 
o Added numerous examples suggested via public comments 


## Page 57

NIST SP 800-218r1 ipd (Initial Public Draft) 
 
SSDF Version 1.2: Recommendations for  
December 2025 
 
Mitigating the Risk of Software Vulnerabilities 
47 
569 
570 
571 
572 
573 
574 
575 
576 
577 
578 
579 
580 
581 
582 
583 
584 
585 
586 
587 
588 
589 
590 
591 
592 
593 
594 
595 
596 
o Added “Example X” to the beginning of each notional informative example 
• References 
o Added EO14028, NISTLABEL, SP800161, SP800216 
o Updated BSIMM, OWASPASVS, OWASPMASVS 
o Updated NISTDVS to IR8397 
• Editorial 
o Made minor wording changes throughout the document 
o Added definitions of “provenance,” “artifact,” and “evidence” 
Draft published September 2021 
• Practices 
o Added PO.5 
o Deleted PW.3 (merged into PW.4) 
• Tasks 
o Added PO.1.2, PO.5.1, PO.5.2, PS.3.2, PW.1.2 
o Moved PW.3.1 to PO.1.3; moved PW.3.2 to PW.4.5; moved PW.4.3 to PW.1.3 
o Demoted PW.5.2 to a PW.5.1 example 
• References 
o Added CNCFSSCP, IEC62443, ISO29147, ISO30111, NISTDVS, OWASPMASVS, 
OWASPSCVS 
o Updated BSAFSS, BSIMM, OWASPASVS, PCISSLC 
o Deleted OWASPTEST 
• SSDF Table Conventions 
o Retired identifiers for deleted/moved practices and tasks (PW.3, PW.3.1, PW.3.2, 
PW.4.3, and PW.5.2) 
o Added colored borders and shaded rows for each group of practices; indicated 
retired practices and tasks by a lack of shading 
• Converted the content from a white paper to a Special Publication 800-series document 
• Added Appendix A 
