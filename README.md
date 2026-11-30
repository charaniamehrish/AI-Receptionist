# Mia | AI Receptionist for Magical Waxing

**ENTR 5000 Final Project · Mehrish Charania · University of Georgia**

*Let your team focus on the client in front of them.*

## The opportunity

Magical Waxing is a salon business where employees balance helping customers in person with answering incoming phone calls. A receptionist may be checking out a customer when another customer calls to ask about services, prices, locations, or appointment availability. Both customers deserve attention, but one employee cannot always provide it at the same time.

Mia is an AI voice receptionist designed to reduce this interruption. The initial customer is Magical Waxing, but the same problem exists in other appointment-based businesses. The opportunity is to provide a convenient first point of contact for callers while allowing employees to spend more time helping the customers already inside the salon.

The goal is not to replace every responsibility of a human receptionist. Instead, Mia is intended to handle routine questions and standard appointment requests, with a human available when an unusual situation requires judgment.

## The work

I began by identifying the information a receptionist needs to answer common questions. With guidance from the owner of Magical Waxing, I developed a salon-specific knowledge base covering services, prices, locations, and frequently asked questions. The repository contains the receptionist manual, system instructions, and a launch checklist. The October documentation includes 170 caller questions and 82 menu entries; these need ongoing owner review to remain accurate.

I initially explored ElevenLabs as a platform for creating a natural conversational voice. During development, I shifted to Wowcall.ai and configured Mia's voice and instructions there. I also explored how appointment scheduling could connect to SimplyBook.me, the salon's scheduling system.

The experience is designed to begin with Mia's greeting: “Thank you for calling Magical Waxing. This is Mia. How can I help you today?” A caller can then ask a routine question or request an appointment. Mia should provide information based on the salon's approved knowledge base and confirm a booking only when the scheduling system returns a successful result.

The repository preserves the instructions and supporting documents behind the prototype. The voice platform and its live integrations are external to GitHub. This submission does not establish that the telephone connection or automatic booking integration is production-ready.

## Demonstration

A useful demonstration is a customer calling to request an eyebrow waxing appointment. Mia should identify the requested location and service, ask for the customer's preferred time, and check the actual scheduling system before confirming anything. If the connection is unavailable, Mia should explain that she cannot confirm the appointment and offer an appropriate human follow-up.

A second demonstration is a simple question about salon hours or services. Together, these examples illustrate the two main intended benefits: convenient answers for callers and fewer interruptions for salon employees.

A promotional video is a separate submission item. The demonstration scenario above describes intended behavior, not a verified completed booking.

## The learning

The project began with the idea that a voice assistant could answer calls and book appointments. As development progressed, the challenge became less about making an AI sound human and more about making it dependable in a real business environment.

One important setback occurred when the telephone number stopped working on a presentation day. That experience highlighted the difference between demonstrating an assistant in a controlled environment and depending on it for customer calls. Even a convincing voice is not useful if customers cannot reach it.

Another lesson was the importance of accurate information. A salon assistant needs to know which locations are operating, which services are offered, and when it should avoid making promises. Incorrect prices or duplicate appointments could create additional work for the employees Mia is intended to help.

The project also showed the value of starting with a specific customer and a narrow use case. Working with Magical Waxing provided access to business information and feedback that would have been harder to obtain by building a general-purpose receptionist without a real customer in mind.

## The next step

The next priority is to verify the telephone connection and appointment integration through repeated end-to-end tests. A successful test should result in exactly one correct appointment in SimplyBook.me, with no fabricated availability or duplicate bookings. The owner should also review the knowledge base and approve any business policies before launch.

After these checks, a small pilot could collect employee and customer feedback. Useful measures would include the number of routine calls resolved, booking accuracy, calls requiring human assistance, and interruptions avoided. These measures are proposed evaluation criteria rather than results already established.

If Mia proves reliable in the salon, the concept could be adapted for other appointment-based businesses. A future commercial offering could combine a configurable voice assistant with business-specific information, scheduling integrations, and ongoing support. The immediate objective, however, remains a dependable experience for Magical Waxing.

## Project resources

- [Upload-ready receptionist manual](Magical_Waxing_Receptionist_Manual.txt)
- [Readable receptionist manual](Magical_Waxing_Receptionist_Manual.md)
- [Voice-agent system instructions](Voice_Agent_System_Prompt.txt)
- [Owner launch checklist and acceptance tests](Owner_Launch_Checklist.md)
- [Magical Waxing website](https://magicalwaxing.com/)

Use GitHub's **Code → Download ZIP** to download the repository. Upload only one manual version to avoid duplicate retrieval. Calendar booking, texts, transfers, and cancellations require working integrations. Location status and prices must be reviewed before deployment.

*Final ENTR 5000 project documentation. Prototype status; production readiness has not been independently verified.*
