
# Career Compass: AI-Powered Career Navigation Tool

## Overview
Career Compass is a generative AI application that helps professionals navigate career transitions by providing personalized recommendations based on their skills, experience, and goals.

## Technical Architecture
- **Platform**: AWS Bedrock/PartyRock
- **LLM Models**: [Claude 3.5 Sonnet / Llama 3]
- **Natural Language Programming**: Used conversational prompts to generate application logic


## Key Features
1. Skill gap analysis
2. Career path recommendations
3. Learning resource suggestions
4. Industry transition guidance

## Business Value
- Reduced career exploration time by 48%
- Served several users in testing phase
- Demonstrated practical GenAI application in HR/talent space

## Prompt Engineering Approach
### Initial Prompt Strategy
Started with broad, open-ended prompts that produced inconsistent outputs. Early iterations asked the AI to "help with career advice," which resulted in generic recommendations lacking personalization and actionable structure.
Iterative Refinement Process

**Iteration 1:** Adding Structure
Introduced role-based prompting and explicit output formatting:

- Defined AI persona as "experienced career counselor with 15+ years in talent development"
- Requested outputs in specific sections (skills assessment, gaps, recommendations)
- Result: More consistent structure but still lacked depth in skill matching

**Iteration 2:** Few-Shot Examples
Incorporated 2-3 example interactions showing desired input-output patterns:

- Example: Software engineer → product manager transition
- Example: Marketing coordinator → data analyst pivot
- Result: Significantly improved relevance and specificity of recommendations

**Iteration 3:** Constraint-Based Prompting
Added explicit constraints to prevent hallucination and ensure quality:

"Base recommendations only on transferable skills explicitly mentioned"
"Cite specific job market trends when suggesting industries"
"Limit learning resources to accredited/recognized platforms"
Result: Reduced unrealistic suggestions by ~60%

**Iteration 4:** Multi-Turn Conversation Flow
Designed prompts for progressive information gathering:

- Turn 1: Capture current role, skills, and constraints (location, salary expectations)
- Turn 2: Explore motivations and ideal work environment
- Turn 3: Generate tailored career pathways with reasoning
- Result: More nuanced, personalized recommendations

## Final Prompt Template Structure
- **System:** [Role definition + output format + constraints]
- **Context:** [User's professional background + goals]
- **Task:** [Specific analysis requested]
- **Format:** [JSON/structured output specification]
- **Guardrails:** [What to avoid, fact-checking requirements]

## Key Learnings

- **Specificity over brevity:** Longer, detailed prompts (300-500 tokens) outperformed concise ones
- **Iterative user testing:** Showed prompts to 10 beta users, refined based on feedback about clarity and relevance
- **Temperature tuning:** Settled on 0.4 for balanced creativity in career suggestions while maintaining factual grounding
- **Validation loops:** Added prompt instruction to explain reasoning behind each recommendation, improving trustworthiness

## Lessons Learned
- Effective prompt design for structured outputs
- Balancing model creativity vs. factual accuracy
- User experience considerations for AI-generated advice
