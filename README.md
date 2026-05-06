# AI4SG_Team-8-
##
# Problem
Low-income Filipino residents in the Bay Area face significant barriers to accessing food assistance due to complex administrative English. As they cannot understand the food banks' schedules and requirements, they often waste time traveling to food banks only to be turned away, worsening their food insecurity. Our project addresses Sustainable Development Goal 2: Zero Hunger by enhancing access to food for vulnerable population.
##
# AI Capability
Our project ultilizes AI text generation, structured extraction, and image analysis abilities to simplify the food resource search for users. The image analysis translates user queries from English to their prefer language Tagalog, and save the data to our database. Structured extraction processes users' data (e.g., income) and food bank information to extract key details (e.g., eligibility). Text generation can answer further questions by matching user query with the extracted food bank information, translating and simplifying the complex administrative English information into culturally appropriate Tagalog. 
##
# Workflow
Input: User provides an image of a food bank flyer or a text query.
Processing: The system extracts structured fields (Location, Docs Needed, Eligibility) and synthesizes a localized instruction in Tagalog.
Output: A clear, actionable guide for the user.
Action: The user visits the food bank with the correct documents or understands if they are ineligible before traveling.
##
# Failure Case
In our edge case elicitation, we tested a scenario where a family with older children (aged 4, 7, and 9) attempted to get baby formula. Although the AI extracted the fields correctly, it failed to recognize the real-world barrier for this specific family. By telling them in Tagalog to "Bring your PG&E bill to get milk (gatas) for the children," the AI sets them up for two failures:being denied because they sub-lease and have no bill in their name, and their children (4, 7, and 9) are not "infants." This surfaces a critical failure where the AI follows instructions but lacks the "common sense" or context to warn an user about strict administrative rules. We will address this problem by adding an explicit eligibility check step in the prompt instructions. 
##
# Oversight and Tradeoff
We propose a "Human-in-the-Loop" verification step where the AI output is flagged if it detects high-stakes eligibility constraints. Alternatively, we could add a "pre-screening" layer that explicitly asks the user for household details before generating instructions. Tradeoff: Adding a pre-screening verification step improves user experience and prevents wasted travel, but it increases the friction and time-to-answer for the user.

