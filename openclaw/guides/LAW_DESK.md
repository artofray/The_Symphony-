# Law Desk (idea, not running)

A Quantum Oasis law section: a lead agent with sub-agents that keep learning
case law. The character is a cartoon-courtroom lawyer in the spirit of adult
animated satire, with an original name, look and voice.

## How it would work

- **The character is the comedy. The research is not.** Jokes never appear
  inside a legal finding.
- **Library, not memory.** "Constantly training" means adding new opinions to a
  searchable library every day. That is cheaper than retraining a model, and
  every answer can point to its source.
- **Source:** start with CourtListener, the Free Law Project's public case law
  collection. Check its current terms and limits first.
- **Sub-agents:** one finds cases, one argues the other side, and one opens
  every citation to confirm that it exists and says what is claimed. No
  confirmed citation, no answer.
- **First subjects:** parody and publicity rights, copyright, contracts, and
  children's privacy, because current projects need them.
- **Compute:** a fixed share of spare compute, with a hard daily cap.
- **Limit:** it prepares questions and research for a licensed lawyer. It does
  not give legal advice, file anything or sign anything.

## Ray decides

- What share of spare compute it gets
- The lawyer's name
- Which licensed lawyer reviews its work
