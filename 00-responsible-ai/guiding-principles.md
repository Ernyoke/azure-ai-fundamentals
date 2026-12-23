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

## Principle of Inclusiveness

- AI systems should be accessible to people with different abilities, languages, and backgrounds
- Involve people with different needs in design and testing to identify barriers that might prevent them from using the system
- For example, a voice assistant that also accepts typed commands lets people with speech impairments use the same features

## Principle of Transparency

- People should know when they are interacting with AI and understand what the system can and cannot do
- When AI influences a decision, explain the main factors behind the result in terms the affected person can understand
- For example, a loan applicant should be told that high debt relative to income contributed to a rejection, rather than seeing only a risk score

## Principle of Accountability

- The people and organizations that develop and use AI remain responsible for its decisions and their consequences
- Assign responsibility for monitoring the system, investigating mistakes, and correcting harmful outcomes
- For example, a loan officer should be able to review an appeal and overturn an incorrect AI recommendation