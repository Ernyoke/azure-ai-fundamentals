# Six Principles of AI Development

- Fairness
- Reliability and safety
- Privacy and security
- Inclusiveness
- Transparency
- Accountability

## Principle of Fairness

- AI systems should treat people in similar situations fairly, regardless of characteristics such as age, gender, or ethnicity
- Training data can reflect past discrimination. Compare results across groups to check for bias that overall accuracy might hide
- For example, a hiring model trained on past hiring decisions might favor men over equally qualified women
- Fairness considerations:
    - **Training data bias:** a model can learn unfair patterns if the training data underrepresents certain groups or reflects past discrimination
    - **Performance parity:** check whether the model makes errors at similar rates across groups, such as rejecting equally qualified applicants
    - **Sensitive feature leakage:** even if race or ethnicity is excluded, a model may infer it from other information, such as a postal code
    - **Allocation vs. quality of service:** allocation concerns who gets an opportunity, such as an interview. Quality of service concerns how well the system works for each group, such as how accurately it transcribes different accents
    - **Feedback loops:** biased decisions can reinforce themselves when their outcomes become training data for future decisions

## Principle of Reliability and Safety

- AI systems should work consistently under expected conditions and avoid causing harm when something goes wrong
- Test the system with unusual or incomplete inputs and define when it should stop or ask a person for help
- For example, if a warehouse robot loses contact with its sensors, it should stop rather than continue moving
- Reliability and safety considerations:
    - **Edge case coverage:** test rare but plausible situations, such as a warehouse robot encountering a fallen shelf
    - **Failure modes:** identify how the system could fail and how it should respond safely, such as stopping when sensors disagree
    - **Adversarial robustness:** the system should resist deliberate attempts to mislead it, such as altered signs designed to fool a camera
    - **Human override:** people should be able to intervene, for example by stopping a robot that fails to detect an obstacle
    - **Degradation under distribution shift:** accuracy can drop when real-world inputs differ from the training data, such as when a robot trained in daylight operates at night
    - **Testing rigour:** use repeatable tests and clear pass criteria to verify that the system still meets safety requirements after each update
    - **Safety boundaries and guardrails:** safety boundaries define what the system may do, while guardrails help enforce those limits. For example, a robot's speed limit near workers is a boundary, and its automatic speed limiter is a guardrail


## Principle of Privacy and Security

- AI systems should respect how people allow their personal data to be used and protect it from unauthorized access
- Privacy concerns what data is collected, why it is used, and how long it is kept. Security concerns how that data is protected
- For example, a medical chatbot should collect only the patient details it needs and restrict access to conversation records
- Privacy and security considerations:
    - **Data minimisation:** collect only what the task requires, such as an age range instead of a full date of birth
    - **Consent and transparency:** explain what data you collect and how you will use it, and obtain informed consent when required
    - **Training data and privacy:** models can memorise and reveal sensitive details, so remove unnecessary personal information before training
    - **Model inversion and extraction attacks:** inversion aims to infer sensitive information about the training data, while extraction aims to copy the model's behaviour
    - **Secure infrastructure:** encrypt data in storage and in transit, and give users only the access they need
    - **Synthetic data:** artificially generated records can reduce the need for real personal data, but may still reveal details about individuals
    - **Regulatory compliance:** follow applicable data protection laws, such as the EU's GDPR, including rules on data retention and deletion

## Principle of Inclusiveness

- AI systems should be accessible to people with different abilities, languages, and backgrounds
- Involve people with different needs in design and testing to identify barriers that might prevent them from using the system
- For example, a voice assistant that also accepts typed commands lets people with speech impairments use the same features
- Inclusiveness considerations:
    - **Accessibility:** support people with disabilities by providing features such as captions for spoken responses and compatibility with screen readers
    - **Language and cultural breadth:** support different languages, dialects and cultural conventions, such as regional date formats
    - **Digital divide:** account for unequal access to devices and reliable internet, for example by offering a low-bandwidth text mode
    - **Representation in training data:** include examples from the groups the system will serve, such as a range of accents when training a speech recognition model
    - **Participatory design:** involve people from different backgrounds and with different abilities in deciding how the system should work and testing it
    - **Avoid exclusionary defaults:** choose default settings that do not create barriers, such as letting users type from the start instead of requiring a voice command to enable text input

## Principle of Transparency

- People should know when they are interacting with AI and understand what the system can and cannot do
- When AI influences a decision, explain the main factors behind the result in terms the affected person can understand
- For example, a loan applicant should be told that high debt relative to income contributed to a rejection, rather than seeing only a risk score
- Transparency considerations:
    - **Explainability:** describe in plain language which factors influenced a particular prediction or recommendation
    - **Model cards and documentation:** a model card summarises the model's intended uses, training data, evaluation results and known limitations
    - **Confidence and uncertainty communication:** flag uncertain results so users know what to verify, such as a low-confidence income figure extracted from a payslip
    - **Disclosure of AI involvement:** tell people when AI assists with a decision, such as screening their loan application
    - **Auditability:** keep records of the model version, inputs and outputs so authorised reviewers can trace how a recommendation was made
    - **Limitations communication:** tell users when the system may perform poorly, such as when reading handwritten forms if it was trained only on printed text

## Principle of Accountability

- The people and organizations that develop and use AI remain responsible for its decisions and their consequences
- Assign responsibility for monitoring the system, investigating mistakes, and correcting harmful outcomes
- For example, a loan officer should be able to review an appeal and overturn an incorrect AI recommendation
- Accountability considerations:
    - **Clear ownership:** name the person or team responsible for the system's outcomes and for correcting mistakes
    - **Human oversight:** give people the authority to review and override AI recommendations, especially when decisions affect access to services such as loans
    - **Governance structures:** establish rules for who can approve a model for use and when concerns must go to a review board
    - **Audit trails and lineage:** audit trails record who did what and when, while lineage traces which data and model versions contributed to a result
    - **Regulatory compliance:** check that the system meets applicable legal requirements and keep evidence of compliance, such as records of required risk assessments