---
title: ''
summary: 'Wenbo Zhang (张文博) studies how wearable sensors reveal muscle effort, loading and hand force, and how feedback can help people adjust their movements.'
date: 2026-10-06
type: landing

seo:
  title: 'Wenbo Zhang | Human-Centred Sensing, Modelling and Interaction'
  description: 'Wenbo Zhang (张文博) studies how wearable sensors reveal muscle effort, loading and hand force, and how feedback can help people adjust their movements.'

design:
  spacing: '0'

sections:
  - block: research-home
    id: home
    content:
      hero:
        name: Wenbo Zhang · 张文博
        title: Human-Centred Sensing, Modelling and Interaction
        role: PhD Candidate, South China University of Technology · Former Visiting PhD Researcher, UCL (Mar–Aug 2026)
        text: Two movements can look alike while placing very different demands on the body. I use wearable sensors and machine learning to study what movement alone cannot tell us, from muscle effort during exercise to grip force during hand–object interaction. I also design feedback that people can use while moving, such as sound that helps them notice changes in effort without looking at a screen.
        image: home/wenbo-campus.jpg
        image_alt: Wenbo Zhang standing in front of a historic university building
        actions:
          - text: Publications
            url: /publications/
            style: primary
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
          - title: Inferring body states
            text: When two movements look alike, which wearable signals reveal differences in muscle activation, loading or force?
            projects: KineticsSense · HALO · WatchForce
          - title: Reliability across users
            text: How much calibration does a model need when a different person wears the sensors, changes their placement or tries a new movement?
            projects: WatchForce · PPGSpeech
          - title: Feedback during movement
            text: When should a system give feedback, and in what form, so that a person can adjust their movement while staying focused on the task?
            projects: MuscleSense · HALO-Agent
        summary: The central challenge is to learn from expensive lab-grade ground truth while keeping sensing sparse, calibration practical, and feedback useful in everyday settings.

      featured:
        title: Featured Work
        items:
          - title: MuscleSense
            image: research/musclesense.png
            alt: MuscleSense auditory biofeedback system overview
            status: Published
            tone: published
            venue: ACM IMWUT 2026
            text: Thigh-worn sensors turn changes in muscle effort into sound so people can adjust their movement during lower-limb exercise.
            url: /publications/musclesense/
            links:
              - text: Publication
                url: /publications/musclesense/
              - text: DOI
                url: https://doi.org/10.1145/3831987
                external: true
              - text: Project
                url: /projects/musclesense/
          - title: KineticsSense
            image: research/kineticssense.png
            alt: KineticsSense multimodal wearable sensing framework
            status: Published
            tone: published
            venue: ACM IMWUT 2025
            text: Estimating lower-limb muscle activation and movement kinetics from sparse wearables.
            url: /publications/kineticssense/
            links:
              - text: Publication
                url: /publications/kineticssense/
              - text: DOI
                url: https://doi.org/10.1145/3749462
                external: true
          - title: HALO
            image: research/halo.png
            alt: HALO hidden activation-loading state inference overview
            status: Accepted
            tone: accepted
            venue: ACM IMWUT 2026
            text: Organising muscle activation and biomechanical loading into interpretable body states.
            url: /publications/halo/
            links:
              - text: Publication
                url: /publications/halo/
              - text: Project
                url: /projects/halo/
        related:
          - title: WatchForce
            venue: Computer Methods and Programs in Biomedicine, 2026
            text: A wrist-worn PPG sensor and an IMU estimate hand force during grasping.
            url: /publications/watchforce/
          - title: PPGSpeech
            venue: IEEE Internet of Things Journal, 2026
            text: A neck-worn optical sensor detects the small movements of silent articulation to recognise spoken commands without audible speech.
            url: /publications/ppgspeech/
          - title: HALO-Agent
            venue: WearAgent workshop paper, UbiComp/ISWC 2026
            text: A body-state representation gives wearable agents context about a person's movement and effort.
            url: /publications/halo-agent/

      service:
        title: Academic Service
        text: 'Invited to review for [*Information Fusion*](https://www.sciencedirect.com/journal/information-fusion) (2026).'

      updates:
        title: Latest Updates
        items:
          - date: 14 Oct 2026
            datetime: 2026-10-14
            text: MuscleSense featured in the Sports Injury and Performance session at ACM UbiComp/ISWC 2026 in Shanghai.
            url: https://www.ubicomp.org/ubicomp-iswc-2026/accepted-papers/
          - date: 12 Oct 2026
            datetime: 2026-10-12
            text: HALO-Agent was on the programme at WearAgent, the UbiComp/ISWC 2026 workshop on personal wearable agents.
            url: https://wearagent.github.io/
          - date: Oct 2026
            datetime: 2026-10
            text: HALO was accepted by ACM IMWUT 2026.
          - date: Aug 2026
            datetime: 2026-08
            text: Completed a six-month visiting research stay at University College London with Prof. Jagmohan Chauhan.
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
        title: Let's talk wearable intelligence.
        text: I welcome research discussions and collaborations on multimodal human sensing, wearable intelligence, mobile health, and human-centered AI.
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
