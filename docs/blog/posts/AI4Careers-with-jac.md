---
date: 2026-03-12
authors:
  - myzleo
categories:
  - Jac Programming
  - Web Development
  - AI
slug: how-we-create-AI4Careers
---

# Building AI4Careers: Breaking the Information Barrier Around Career Fairs

Career fairs are often presented as exciting opportunities, but for many students they can also feel overwhelming, opaque, and deeply unequal. Some students arrive with polished resumes, strong networks, and a clear list of target companies. Others walk into the same room with far less information: they do not know which companies are actually a good fit, what those employers are looking for, whether sponsorship is supported, or even how to begin a meaningful conversation with a recruiter.

That gap in information was the problem we wanted to address.

Over the course of this semester, our team built **AI4Careers**, an application designed to make the career fair experience more accessible, more informed, and more supportive for students. At its core, AI4Careers is meant to **break the information barrier** around career fairs and provide students with a better experience at no cost. Instead of forcing users to gather scattered information from spreadsheets, websites, and hallway conversations, the platform brings everything together in one place and layers AI assistance on top of it.

## What AI4Careers Is Designed to Do

AI4Careers begins with a simple premise: students should not have to navigate a career fair blindly. To support that goal, we built the application around several connected capabilities.

### 1. A searchable, filterable company database

The first part of the experience is visibility. We worked with structured career fair data so that students can browse the full list of participating companies and filter based on factors that actually matter to them, such as recruiting category, location, and sponsorship status. Instead of scanning a long spreadsheet or a school website manually, students can move through company information in a much more targeted way.

This part is especially important because it shifts the student experience from passive browsing to intentional planning. A user can identify relevant companies before the fair begins, explore details about them, and decide where their time and energy will be best spent.

### 2. Resume upload and parsing

The second major feature is resume support. Users can upload a resume file directly into the platform, and the system automatically parses that file into an internal structured format. This step matters because it creates the foundation for everything else: once the resume is structured, the platform can reason over the student’s skills, experience, projects, and background in a much more useful way than if the resume remained a static PDF.

In practice, this means the resume becomes not just a document, but a source of context that powers recommendations and AI assistance across the application.

### 3. AI-powered resume and interview preparation

Once a resume is inside the system, AI4Careers supports several forms of preparation:

- overall resume polishing and rewriting
- improving the language of experience entries so the student can tell a stronger and clearer story
- tailoring a resume for a particular company or role
- generating elevator pitches
- helping students prepare for behavioral questions

This was one of the most meaningful parts of the project for me. Career fair preparation is not only about identifying the right companies; it is also about helping students present themselves with more confidence. Many students already have strong experiences, but they do not always know how to phrase them effectively. AI can be especially helpful in that gap between *having experience* and *communicating experience well*.

### 4. AI matching and visual recognition during the fair

The most ambitious part of the platform is the conversational AI component. AI4Careers supports a matching workflow that compares the student’s resume against companies in the database and identifies the top opportunities for that student. To make this useful, we built a scoring system that considers multiple factors such as skills, experience, domain alignment, role type, degree requirements, sponsorship, and location.

This allows the system to do more than simply say whether a company is “good” or “bad.” It provides a reasoned ranking of which companies are likely to be the best fit for a student at a given career fair.

In addition, we built a visual recognition feature. If a student is physically walking around the career fair and sees a company booth, they can take a photo, upload it, and let the AI recognize the company logo. The system can then connect that company back to the student’s resume and return a fit score. That transforms the app from a preparation tool into a real-time companion during the event itself.

## The Current Scope and Its Limitations

At the moment, AI4Careers is focused on **University of Michigan students** and uses a University of Michigan career fair dataset as its working example. This is a limitation, but it is also a realistic starting point. Good infrastructure often begins with a specific community before it expands outward.

Our long-term plan is to support more schools and more career fairs by working with additional datasets and, ideally, with institutional partners. The current version demonstrates the workflow and proves the concept, but it is not yet the fully generalized platform we would like it to become.

## Future Directions

There are two main directions we want to continue pursuing.

First, we want to refine the experience within the product itself. There are many details that can still be improved, and there is room for additional features related to recruiting, preparation, and follow-up.

Second, we want to expand the database side of the system by collaborating with more schools and incorporating more career fair datasets. The more comprehensive the company data becomes, the more broadly useful the platform can be.

## Technical Architecture

From a technical perspective, AI4Careers is built as a full-stack application:

- **Frontend:** React
- **Backend:** Jac and Jaseci
- **Database:** SQLite
- **Default AI model:** GPT-4o-mini
- **Visual recognition model:** GPT-5.4 family model for image-based company recognition

One of the things I found especially interesting was how cleanly the pieces could be organized through Jac and Jaseci. A simplified excerpt from the backend entry point captures the structure well:

```jac
import from auth { Signup, Login, Me, UpdatePreferences }
import from career_fair { ListCompanies, GetCompany, RankCompanies }
import from ai_chat { ChatWithAI, GenerateElevatorPitch }
import from resume_telling {
    RTUploadResume, RTTailorResume, RTMatchSkills,
    RTGenerateCoverLetter, RTBuildStory
}
```

Even in a small snippet, it becomes clear that the platform is not just a chatbot. It is a system made up of authentication, structured database access, resume workflows, company matching, and AI-driven assistance layered together.

## Reflections on Building with Jac

One of the strongest impressions I am taking away from this project is that **Jac** is a genuinely unusual and creative programming language. The underlying idea of organizing workflows through graph-oriented thinking is not something I had seen before in this form. At first, that uniqueness made the learning process difficult. Coming into the course, we had limited time and had to become productive with a language that was new to us, while also building an actual application.

That early phase was challenging and, honestly, sometimes frustrating. Learning syntax is one thing; learning how to think in a new programming model is another. During that period, both the teaching team and LLM assistance were extremely helpful. They helped us understand syntax details, debug early issues, and reduce the friction of learning an unfamiliar stack.

What was interesting, though, was that once we became more comfortable with Jac, the development process started to feel much smoother. The initial investment was high, but the momentum afterward was real.

## Reflections on Teamwork

This project was also a reminder that building software is never just a technical process. It is a collaborative one. AI4Careers was the result of teamwork, discussion, disagreement, revision, and compromise. Our team did not always agree immediately on design choices or feature priorities, but those moments of conflict were also valuable. They pushed me to listen more carefully, to be more open to other people’s ideas, and to become less attached to my own first instinct.

In that sense, this project was not only about building an app. It was also an opportunity to become better at working with others.

## The Role of Vibe Coding

Another point that deserves honest mention is the role of what people now call **vibe coding**. Throughout this project, LLM-assisted development played an important role in speeding up implementation, helping us iterate faster, and making it easier to learn Jac while we were building. It did not remove the need for judgment, debugging, or design decisions, but it absolutely improved our efficiency and shortened the distance between idea and prototype.

For a student team working under time constraints, that made a major difference.

## Closing Thoughts

AI4Careers began as an attempt to solve a very practical student problem: career fairs contain a lot of opportunity, but also a great deal of information asymmetry. By combining a structured company database, resume workflows, and AI assistance, we tried to build a tool that helps students prepare better, decide faster, and engage more confidently.

There is still a long way to go, but I am proud of what our team built and of what we learned while building it.

If you would like to try the platform, please visit:

[https://ai-4-careers.vercel.app/](https://ai-4-careers.vercel.app/)

Thank you for reading.
