---
title: ''
summary: 'Wenbo Zhang (张文博) researches wearable sensing, personalised models of human movement and feedback for physical interaction.'
date: 2026-12-14
type: landing

seo:
  title: 'Wenbo Zhang | Human-Centred Sensing, Modelling and Interaction'
  description: 'Wenbo Zhang (张文博) researches wearable sensing, personalised models of human movement and feedback for physical interaction.'

design:
  spacing: '0'

sections:
  - block: research-home
    id: home
    content:
      hero:
        name: Wenbo Zhang
        native_name: 张文博
        title: Human-Centred Sensing, Modelling and Interaction
        role: PhD Candidate, South China University of Technology
        visit: Former Visiting PhD Researcher, University College London (Mar–Aug 2026)
        text: Two movements can look alike yet place different demands on the body. I use a few wearable sensors to estimate muscle activation, biomechanical loading and force. I study how personalised models can turn these estimates into feedback that helps people adjust their movements.
        vision: My long-term goal is to build human digital twins that learn from wearable data and predict how a person will respond to a new task.
        image: home/wenbo-campus.jpg
        image_alt: Wenbo Zhang standing in front of a historic university building
        actions:
          - text: Publications
            url: /publications/
            style: primary
          - text: Academic CV
            url: /uploads/resume.pdf
            download: Wenbo_Zhang_Academic_CV.pdf
            style: secondary
          - text: Google Scholar
            url: https://scholar.google.com/citations?hl=en&user=FuqXhXcAAAAJ&view_op=list_works
            style: secondary
            external: true
          - text: Email Me
            url: mailto:wb.zhang210@outlook.com
            style: secondary

      agenda:
        title: Research Questions
        items:
          - title: Understanding the human body
            text: Which combinations of motion, muscle activity and pressure reveal how a person distributes effort across limbs or fingers?
            projects: PressInPose · KineticsSense · HALO · WatchForce
          - title: Reliable, personalised models
            text: What can a few sensors reliably tell us about an individual? How can we tell a genuine change in movement from a change in sensor placement?
            projects: KneeSense · NiSM · Motion2Press
          - title: Body-aware interaction
            text: When does a sound help someone adjust an exercise? What context does a wearable agent need to give useful feedback?
            projects: MuscleSense · HALO-Agent · PPGSpeech

      featured:
        title: Featured Work
        items:
          - title: MuscleSense
            slug: musclesense
            alt: Thigh sensors and headphones providing feedback during a squat
            venue: IMWUT 2026
            role: First author
            text: A phone translates changes in muscle effort into sound so people can adjust their pace without looking at a screen.
            project: /projects/musclesense/
          - title: HALO
            slug: halo
            alt: Similar squats with different patterns of muscle activation and loading
            venue: IMWUT 2026 · Accepted
            role: First author
            text: How do two squats with similar knee angles differ beneath the surface? HALO estimates patterns of muscle activation and loading.
            project: /projects/halo/
          - title: KineticsSense
            slug: kineticssense
            project: /projects/kineticssense/
            alt: Motion and insole pressure signals used to estimate lower-limb muscle activation
            venue: IMWUT 2025
            role: First author
            text: Combining motion with underfoot pressure helps estimate how leg muscles activate across 11 everyday and exercise activities.
          - title: WatchForce
            slug: watchforce
            project: /projects/watchforce/
            alt: Wrist-worn optical and motion sensors for estimating hand force
            venue: CMPB 2026
            role: Joint first author
            text: A wrist device combines optical pulse signals and motion to estimate how firmly a person grips an object.
          - title: NiSM
            slug: nism
            project: /projects/nism/
            alt: NiSM uses thumb motion and wrist muscle activity to estimate force at each fingertip
            venue: NeurIPS 2026
            role: Co-author
            text: A thumb ring and a wrist sensor provide the two signals used to estimate how force is distributed across the fingers.
          - title: HALO-Agent
            slug: halo-agent
            alt: From wearable signals to a description of body state and feedback from a wearable agent
            venue: WearAgent 2026 · Workshop
            role: First author
            text: A wearable agent uses estimates of effort and loading together with a person’s recent history to interpret a new movement.
            project: /projects/halo-agent/

      future:
        title: Future Research
        items:
          - title: Sparse biomechanical sensing
            text: Which forces and loads can we estimate with fewer sensors, and when should a system report uncertainty?
          - title: Personalised human digital twins
            text: How can we update a model of one person over time and test whether its predictions hold for unfamiliar tasks?
          - title: Motor skill learning
            text: Can changes in grip force or muscle coordination reveal how a skill develops and whether it transfers to a new tool?
          - title: Body-aware human–agent interaction
            text: How should an assistive system adapt its timing and level of help as a person gains skill or tires?

      service:
        title: Academic Service
        items:
          - '**Journal reviewer (2026).** ACM IMWUT and *Pervasive and Mobile Computing*. Accepted an invitation to review for [*Information Fusion*](https://www.sciencedirect.com/journal/information-fusion).'
          - '**Conference reviewer (2026).** ACM UbiComp/ISWC, ACM ISS and AAAI.'
          - '**Community.** Helped organise [WearAgent 2026](https://wearagent.github.io/) and served as an invited panellist at UbiComp/ISWC 2025.'
      honours:
        title: Selected Honours
        items:
          - '**2026** · National Scholarship for Graduate Students'
          - '**2026** · President’s Scholarship, South China University of Technology'
          - '**2025** · China Scholarship Council Joint PhD Scholarship'
          - '**2023** · Silver Medal, Huawei Ascend AI Innovation Competition'

      updates:
        title: Latest Updates
        items:
          - date: 29 Nov 2026
            datetime: 2026-11-29
            text: Our NeurIPS 2026 paper on NiSM, a model for estimating fingertip force from thumb motion and wrist EMG, is available on arXiv.
            url: https://arxiv.org/abs/2611.39611
            label: Read the preprint
          - date: 14 Oct 2026
            datetime: 2026-10-14
            text: Presented MuscleSense in the Sports Injury and Performance session at ACM UbiComp/ISWC 2026 in Shanghai.
            url: https://www.ubicomp.org/ubicomp-iswc-2026/accepted-papers/
          - date: 12 Oct 2026
            datetime: 2026-10-12
            text: Presented HALO-Agent at WearAgent, the UbiComp/ISWC 2026 workshop on personal wearable agents.
            url: https://wearagent.github.io/
          - date: Oct 2026
            datetime: 2026-10
            text: HALO was accepted by ACM IMWUT 2026.
          - date: 2 Sep 2026
            datetime: 2026-09-02
            text: Springer published KneeSense online in the HHME 2025 proceedings. Chenxu Zhang and I contributed equally.
            url: https://doi.org/10.1007/978-981-92-3994-8_8
            label: Read the paper
          - date: Aug 2026
            datetime: 2026-08
            text: Completed a six-month visiting research stay at University College London with Jagmohan Chauhan.
          - date: 22 Jul 2026
            datetime: 2026-07-22
            text: 'Gave an invited seminar at UCLIC, University College London: "Beyond Motion: Body-State-Aware Wearable Intelligence for Human Movement and Interaction."'
            url: https://www.ucl.ac.uk/uclic/events/2026/jul/beyond-motion-seminar-wenbo-zhang
          - date: Jul 2026
            datetime: 2026-07
            text: MuscleSense was accepted by ACM IMWUT 2026.
          - date: Jul 2026
            datetime: 2026-07
            text: WatchForce was published in Computer Methods and Programs in Biomedicine.
          - date: Jun 2026
            datetime: 2026-06
            text: Presented MuscleSense at MobiUK 2026, University of Cambridge.
          - date: Feb 2026
            datetime: 2026-02
            text: PPGSpeech was published in IEEE Internet of Things Journal.
          - date: Oct 2025
            datetime: 2025-10
            text: Invited as a panelist at ACM UbiComp/ISWC 2025 to discuss impact, risks, security, and privacy in ubiquitous computing research.
          - date: Oct 2025
            datetime: 2025-10
            text: Served as a Student Volunteer at ACM UbiComp/ISWC 2025.
          - date: '2025'
            datetime: 2025
            text: KineticsSense and Motion2Press were accepted by ACM IMWUT.
          - date: '2025'
            datetime: 2025
            text: Received the China Scholarship Council Joint Ph.D. Scholarship.
          - date: '2024'
            datetime: 2024
            text: PressInPose was accepted by ACM IMWUT.

      contact:
        title: Let's connect
        text: I welcome collaborations on wearable sensing, human movement modelling, motor learning and adaptive interaction.
        links:
          - text: wb.zhang210@outlook.com
            url: mailto:wb.zhang210@outlook.com
          - text: Google Scholar
            url: https://scholar.google.com/citations?hl=en&user=FuqXhXcAAAAJ&view_op=list_works
            external: true
          - text: LinkedIn
            url: https://www.linkedin.com/in/%E5%BC%A0%E6%96%87%E5%8D%9A/
            external: true
          - text: ORCID
            url: https://orcid.org/0000-0002-0387-6345
            external: true
    design:
      spacing:
        padding: ['0', '0', '0', '0']
---
