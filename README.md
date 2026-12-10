# AI-voice with sarvam 
workflow
<img width="1344" height="756" alt="Gemini_Generated_Image_nu2b5xnu2b5xnu2b" src="https://github.com/user-attachments/assets/b117e019-35fe-4642-b09c-eb24b2d9b6f0" />
<img width="1344" height="756" alt="Gemini_Generated_Image_nu2b5xnu2b5xnu2b (1)" src="https://github.com/user-attachments/assets/ec8978bc-d241-4ee1-b56a-b236ade22353" />
<img width="1344" height="756" alt="Gemini_Generated_Image_nu2b5xnu2b5xnu2b (2)" src="https://github.com/user-attachments/assets/78955fbe-ff25-4872-b142-b277407ccc5b" />

# AI Recruiting Overflow Workflow (Sarvam Voice Agent)

Automated high-volume candidate screening and call overflow handling powered by a multilingual voice agent. When recruiting queues spike, calls go unanswered after hours, or screening backlogs build up, the workflow triggers real-time phone screening and syncs structured candidate outcomes back to the hiring pipeline.

## Key Capabilities

* **Overflow Detection & Call Routing:** Detects recruiter overload, after-hours volume, or screening backlogs and routes excess candidates through an Overflow Trigger API.
* **Multilingual Voice Screening:** Uses Sarvam Voice Agent (Telephony/SIP, Speech-to-Text, conversational orchestration/SOPs, job role knowledge base, and Text-to-Speech) across Indian English, Hindi, Hinglish, Tamil, Telugu, and other supported languages.
* **Structured Qualification Loop:** Verifies basic eligibility, checks skills and language fluency, aligns availability and compensation expectations, answers candidate FAQs, and routes candidates into qualified, unqualified, or escalation paths.
* **ATS & Recruiter Handoff:** Syncs candidate profiles, call transcripts, audio summaries, and screening scores into the ATS/recruiter dashboard for interview scheduling or human review.

## Architecture & Workflow Stages

### Stage 1: Candidate Inflow & Overflow Trigger

* **Input:** Incoming applications from ATS, job boards, and careers portals alongside live recruiter queue/call load.
* **Decision:** Identifies excess/unanswered candidates or growing screening backlogs.
* **Action:** Fires the Overflow Trigger API to initiate inbound or outbound Sarvam AI voice screening.

### Stage 2: Sarvam Voice Agent Engine

* **Telephony & SIP Trunk:** Handles inbound and outbound voice calls.
* **Sarvam STT & TTS:** Converts candidate speech to text across multilingual inputs and renders natural vernacular voice responses.
* **Orchestration & Knowledge Base:** Follows role prompts/SOPs and answers questions using salary bands, qualifications, shift timings, and role requirements.

### Stage 3: AI Agent Screening & Qualification Loop

* **Screening Checks:** Covers verification and basic eligibility (experience, notice period, location), skill check and language fluency, availability and salary alignment, and instant FAQ responses.
* **Routing Outcomes:**
  * **Qualified Candidates:** Meets job criteria and moves forward to the recruiter/ATS stage.
  * **Unqualified / Not Fit:** Logged for automated status updates or future talent pools.
  * **Special Cases / Escalation:** Handled via human fallback or live transfer.

### Stage 4: Recruiter Dashboard & ATS Integration

* **Data Sync:** Updates candidate records and pushes call transcripts, audio summaries, and AI screening scores to the ATS (e.g., Workday, Greenhouse, or custom tracking tools).
* **Recruiter Handoff:** Supports interview scheduling, human recruiter handoff, and review in the recruiter dashboard.

## Project Roadmap (Initial Stage)

- [x] Define end-to-end overflow and screening workflow diagrams
- [ ] Set up webhook / Overflow Trigger API listener and queue threshold rules
- [ ] Configure Sarvam STT, TTS, telephony integration, and role-specific SOP prompts
- [ ] Implement qualification scoring logic and human escalation/transfer rules
- [ ] Build ATS sync payload, transcript/summary storage, and recruiter review views

