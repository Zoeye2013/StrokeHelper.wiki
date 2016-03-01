In this application, rather than creating an Activity for each of the four main screens and 8 sub screens, we used a FragmentActivity with four main Fragments and 8 sub Fragments. In the architecture, MainActivity extends FragmentActivity and has a ListFragment on the left side worked as level one menu navigation, which including:

- Patient. Classes in package 'patient' are for the purpose to present Fragment content for Patient MenuItem. For example Class FragmentPatient.

- Process. Classes in package 'process' are for the purpose to present Fragment content for Process MenuItem. Process Fragment includes second level navigation menu:

  - Door (FragmentDoor). Records the time when patient arrived.

  - Symptoms (FragmentSymptoms). Collects stroke symptoms information of the patient.

  - NIHSS (FragmentNihssTest & FragmentNihssReport). Provide NIHSS test and review of test results.

  - Imaging & Test (FragmentLab). Collects imaging and other medical testing information, such as perfusion CT, quick thromboplastin time, B-gluc.

  - Present conditions (FragmentPresentConditions). Collects patient's present conditions for guiding doctors in thrombolysis decision making. Information such as are there active bleeding or acute bleeding tendency, are there suspicion of cardiovascular infections.

  - Medical history (FragmentAnemnesis). Collects patient's previous medical history, such as prior cerebrovascular incidents, history of diseases increasing tendency for bleeding, history of significant bleeding/ris within 1 month.

- Thrombolysis. Classes in package 'thrombolysis' are for the purpose to present Fragment content for Thrombolysis MenuItem. Thrombolysis Fragment also includes second level navigation menu:

  - Thrombolysis decision (FragmentThrombolysisDecision). Guides doctor to make the decision whether to give thrombolysis treatment, record the time when decision is made, and presents the contraindications and other important information for treatment.

  - Thrombolysis follow-up (FragmentThrombolysisFollowUp). Once the doctor decide to give thrombolysis treatment, the follow-up process is activated. It guides the dose of Alteplase should give to patient, and provide control CT, NIHSS test and Blood pressure follow-up, for following 24 hours.

- Summary. Classes in package 'summary' are for the purpose to present Fragment content for Summary MenuItem. FragmentSummary loads and presents data from classes such as SummaryGeneral, SummaryFindings, SummaryAnamnesis.

 Figure 1 show the architecture of StrokeHelper Application.

![](https://cloud.githubusercontent.com/assets/3183689/13439006/3e155da2-dff4-11e5-93a6-496d52b861cd.jpg)

                    Figure 1 Architecture of StrokeHelper


We use SQLite database in this application for data persistent, and we apply DAO pattern. Classes in the package "data" are for this purpose.

- Class DataBaseManage is responsible for execute sql to communicate with the database.

- AppViewModel works as a ViewModel to separate data handling from Fragments and Activities.

- Rest Classes name ended with TableDAO are corresponding Data access objects(DAO).

