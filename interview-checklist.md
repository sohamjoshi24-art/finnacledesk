# Your interview checklist

Eight questions an interviewer is likely to ask about a project like this. At the end of each module, fill in the rows that module covers, **from your own build**: the file that does it, what you saw in a done check, and one number from the steps under a reply or from LangSmith. By the end of Module 6, this page is your script.

Page 01 copies this file into your `FinnacleDesk` project; fill it in there. Git saves it with your work, and the starters never overwrite it.

Some answers come from what **you** built, and some from the full FinnacleDesk your facilitator shows. Say which is which: "I built the claims tool; the full version adds an allow-list of tools" is a strong, honest answer.

| # | The question | Modules that give you the answer | What to point to |
|---|---|---|---|
| 1 | Walk me through your architecture. Why this many parts? | 1, 3a, 3b, 6 | The chat page, the server, `handle()`, the agent and its tools; what you would not add, and why |
| 2 | How do you know the AI's answer is right? | 2, 6 | The rule ID quoted from the search; the code that removes a made-up rule ID; your evals |
| 3 | What is the agent not allowed to do, and how is that enforced? | 3a, 3b, 4, 5 | The claims tool with no employee-ID input; the refusal before any AI call; the 4-call limit; the code deciding the claim; the manager's approval |
| 4 | What happens when the model's API fails or limits you? | 1 | Three tries with a growing wait, then an apology; the Wi-Fi done check |
| 5 | What data goes to the model, and should it? | 1, 3a | Made-up data only; keys in `.env`; the asker never taken from the message |
| 6 | Which data structure or algorithm does your system rely on, and why? | 2, 3b, 4, 5 | See the table below |
| 7 | What does one answer cost, and how slow is it? | 1 to 4, 6 | The tokens and seconds under a reply; the cost in LangSmith; why Module 3b needs two or three AI calls; the cost and latency lines in your eval report |
| 8 | What did you build, and how did you work? | All | Your Git tags; the piece you built in each module and what was given; Kiro's notes in `guide-history`; one Kiro recommendation you rejected, and why |

## The data structures and algorithms in your build (question 6)

| Module | Where | What it is | Why it matters |
|---|---|---|---|
| 1 | The retries | A wait that doubles each time (exponential backoff) | Gives a busy service room to recover |
| 2 | The handbook search | Vectors compared by similarity; the best k kept (top-k) | Finds meaning, not matching words |
| 2 | The rule-ID check | A set of the IDs the search returned | Membership is checked in one step, however many rules there are |
| 3b | The agent | A graph: a model step, a tool step, and an edge that checks the limits | The path is fixed and testable; it can't loop forever |
| 3b | The guard | A pattern match on staff IDs, before any AI call | No wording can reach the model with someone else's ID |
| 4 | The rule card | A decision table, read from a file | A limit changes without a code change |
| 4 | The duplicate check | A set of (vendor, date) pairs from the employee's earlier claims | Each duplicate check is one lookup, however many claims there are |
| 5 | The claim's life | A state machine: waiting, then approved or rejected | No claim can skip a step or go back |
| 5 | Exactly once | One conditional update, with a signature (a hash) on the link | The first click wins; a changed link is refused |

## Your notes

For each question, write two or three sentences in your own words, with one real number or file name from your build.

1. I have kept components separate so that they are easy to handle and manage. So the tools, the server, the chat page are kept separate. - Module 3a ---> I build the expense claim tool in finnacle_mcp_server, server.py provided the basic server setup was given. Here chat sends message to handler which is connected to mcp server through the mcp_runtime.py
Module 6 ---> So the tests check that if the system code is working or not and the eval checks how accurate is the AI and is it giving the correct answers or not. This is how we can be more confident about the system.
2. The AI gets the answers from the list of rules that are given and it also displays the rule that it has referred while answering which sugessts the accuracy of the system.
Module 6 ---> I have used the recorded data of gemini to check the AI's accuracy and response. This helps me test the system without generating new API calls and makes the evals consistent too.
3. Module 3a ---> We have implemented the system such that it does not accept any else's claim and uses the the data in metadata. 
Module 4 ---> The AI cannot decide whether to approve or not, it sends the requests to manager for verification.
Module 5 ---> The manager makes the final decision for claims that need review. The system makes sure that only genuine and unchanged links can be used.
4. If it fails, the system tries 3 times with the time intervals of 1 second, 2 seconds, and 4 seconds and if it fails further, it shows a friendly message of crashing. 
5. We have used dummy data and it is passed separately rather than taking it from the chat. Module 3a ---> It uses dummy employee data stored in csv files and identifies the user from the metadata.
6. We have used the vector and cosine rule which helps us determine the closest rule and then approving the top matches. 
Module 4 ---> I used a set of (vendor, date) pairs to quickly identify duplicate claims. I also used date comparisons to check the 30-day limit.   
Module 5 ---> I used HMAC to secure the links and a database update to make sure only the first click is counted. So, clicking again won't change the decision.
7. Each response takes input, output tokens, total tokens and total time take. Here, we have total tokens and total time taken.
Module 6 ---> The evaluation report suggests me that the system is working correct or not. It generates certain parameters such as success rate, hallucination rate, cost, response time. These paramters portray the performance of the system.
Module 4 ---> The exact cost can be determined using langsmith.
8. I worked through the module step wise, and used Kiro to help me and check the codes within the tests. Here, we implemented the Geminin API call in gemini_client.py. 
Module 3a ---> We built get_my_expense_claims with the help of Kiro and implemented the test cases.
Module 4 ---> I implemented decide_claim() in claim_rules.py to check meal limits, deadlines and duplicates. I used Kiro for help and tested the code to make sure everything worked.
Module 5 ---> I worked on the four functions in links.py to create and verify the links and save the manager's decision. I also tested them to make sure everything was working properly.
Module 6 ---> I added two cases in scenarios.yaml to check normal receipts and receipts with hidden instructions. I also connected the evals to GitHub so they run automatically whenever I push changes.