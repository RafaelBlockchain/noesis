NOESIS LANGUAGE SYNTAX CLOSURE SPECIFICATION

Document ID: NOESIS-SYNTAX-001
Version: 0.1.0
Status: PROPOSED NORMATIVE SYNTAX BASELINE
Project: NOESIS — The Operating Language of Intelligent Systems
Repository: RafaelBlockchain/noesis
Branch: main
Target: NOESIS Language Specification 1.0
Related Audit: NOESIS-AUDIT-001

---

1. PURPOSE

This document establishes the proposed normative source syntax for NOESIS.

It resolves the initial language inconsistencies identified in:

- NOESIS-AUDIT-001 — Syntax Inconsistency.
- NOESIS-AUDIT-002 — Missing Intent Declaration.
- NOESIS-AUDIT-003 — Constitution and Grammar Divergence.
- NOESIS-AUDIT-004 — Incomplete Semantic Specification.

The objective is to establish one consistent syntactic foundation for:

- Language declarations.
- Intent-oriented programming.
- Modules and imports.
- Context and evidence.
- Agents and multi-agent systems.
- Reasoning.
- Decisions.
- Policies.
- Actions.
- Workflows.
- Memory.
- Audit.
- Conventional computational operations.

This document establishes syntax and structural contracts. It does not claim to complete every semantic rule, type-system rule or runtime behavior.

Those subjects require dedicated normative specifications.

2. NORMATIVE STATUS AND AUTHORITY

This document is subordinate to the NOESIS Master Language Specification.

Its purpose is to formalize the source-language structure established by that specification.

The following authority order applies:

1. NOESIS Master Language Specification.
2. Approved NOESIS Language Syntax Specification.
3. Approved NOESIS Formal Grammar.
4. Approved NOESIS Semantic Specification.
5. Implementation and tooling.

No implementation may silently introduce syntax that contradicts the approved specifications.

If a conflict is discovered, the conflict must be documented and resolved through an explicit specification revision.

The proposed rules in this document become normative upon approval.

3. OFFICIAL SYNTAX DECISION

3.1 Brace-Based Syntax

NOESIS SHALL use explicit brace-delimited blocks.

Opening and closing braces define structural boundaries.

Example:

intent FraudDetection {
    goal: "Detect suspicious transactions";
}

The language SHALL NOT use indentation as its primary structural delimiter.

Indentation remains a formatting convention.

This decision preserves the structural direction already established in:

- "docs/NOESIS_LANGUAGE_MASTER_SPECIFICATION.md"
- "spec/grammar.ebnf"

3.2 Explicit Statement Termination

Declarations and executable statements SHALL use explicit semicolon termination where required by their grammar production.

Example:

let risk_score: Float64 = 0.85;

return risk_score;

A declaration or statement must not depend on an implementation guessing where it ends.

Semicolons are not required after closing braces that terminate complete declaration or control-flow blocks.

3.3 No Mandatory Semicolon After Block Declarations

Example:

agent RiskAgent {
    input: {
        transaction: Transaction;
    }
}

The closing brace terminates the declaration.

The same rule applies to type, context, evidence, agent, policy, workflow, decision, action, reasoning, swarm and audit declarations.

3.4 Case Sensitivity

NOESIS keywords and identifiers are case-sensitive.

Examples:

intent FraudDetection {
}

"FraudDetection" and "frauddetection" are different identifiers.

Keywords SHALL use lowercase spelling unless a future approved specification explicitly establishes otherwise.

3.5 No Dual Syntax

An implementation must not accept both indentation-based and brace-based syntax as equivalent language forms.

This would recreate the original ambiguity.

One official syntax must exist.

4. SOURCE FILE STRUCTURE

A NOESIS source file SHALL follow this general structure:

module finance.fraud;

import finance.identity;
import finance.transactions;

type Transaction {
    id: String;
    amount: Float64;
}

intent FraudDetection {
    goal: "Detect suspicious transactions";
}

The source file may contain:

1. An optional module declaration.
2. Zero or more import declarations.
3. Zero or more top-level declarations.

An independently compiled source unit SHALL support a module declaration, as established by the master specification.

The exact requirements for module resolution and dependency loading belong to the Module System Specification.

5. MODULES AND IMPORTS

5.1 Module Declaration

The official keyword is:

"module"

Example:

module finance.credit;

Module names use qualified identifiers.

5.2 Import Declaration

The official keyword is:

"import"

Example:

import finance.risk;
import finance.identity;

Aliases may be specified:

import finance.risk as Risk;

The keyword "use" is not an alternative import declaration.

It SHALL NOT be used as a substitute for "import".

5.3 Import Resolution

The syntax establishes the declaration structure only.

The following rules require completion in the Module System and Semantic Specifications:

- Module lookup.
- Import visibility.
- Alias resolution.
- Circular dependencies.
- Duplicate imports.
- Namespace conflicts.
- Dependency version compatibility.

6. TOP-LEVEL DECLARATIONS

The following declaration categories constitute the initial NOESIS language structure:

Declaration| Purpose
"intent"| Defines the intended computational objective
"type"| Defines a user-defined type
"context"| Defines a typed information environment
"evidence"| Defines identifiable supporting information
"agent"| Defines an intelligent execution unit
"swarm"| Defines a coordinated group of agents
"reasoning"| Defines a reasoning operation
"policy"| Defines enforceable constraints
"workflow"| Defines an execution organization
"decision"| Defines possible decision outcomes
"action"| Defines an authorized operation
"audit"| Defines audit requirements
"function"| Defines conventional computational behavior
"const"| Defines a constant declaration

All declarations SHALL use the official brace-based syntax.

The complete declaration grammar must include every category listed above.

Visibility modifiers remain applicable according to the master specification.

7. INTENT — FIRST-CLASS LANGUAGE DECLARATION

7.1 Definition

Intent is a first-class NOESIS declaration.

It represents the declared purpose of a computational program or intelligent system.

Intent is not a comment, prompt, documentation annotation or optional naming convention.

It is part of the source-language structure.

7.2 Basic Syntax

intent FraudDetection {
    goal: "Detect suspicious transactions";
}

7.3 Intent Structure

An intent declaration SHALL support the following conceptual elements:

Identity

The identifier following the "intent" keyword.

Goal

A description of the intended computational objective.

Inputs

The information required to pursue the declared objective.

Expected outcomes

The expected result categories or output contracts.

Constraints

Applicable boundaries, requirements and restrictions.

Example:

intent CreditApproval {
    goal: "Assess loan eligibility";

    input: {
        applicant: Applicant;
        credit_history: CreditHistory;
    }

    output: {
        verdict: CreditDecision;
    }

    constraints: {
        require verified_identity;
        require applicable_credit_policy;
    }
}

The example defines the intended declaration structure. The precise semantic interpretation of each field will be established by the Semantic Specification.

7.4 Intent Relationships

Intent may be associated with:

- Context declarations.
- Evidence declarations.
- Agent declarations.
- Reasoning operations.
- Decision declarations.
- Policies.
- Workflows.
- Authorized actions.

These relationships must be explicit in the program model.

An intent does not automatically execute agents, authorize actions or grant capabilities.

7.5 Intent Validation

The compiler SHALL eventually validate:

- Intent identity.
- Required declaration structure.
- Type compatibility of declared inputs and outputs.
- References to existing declarations.
- Applicable structural constraints.

The exact semantic validation rules belong to the Semantic Specification.

8. CONTEXT DECLARATIONS

Context represents the typed information and execution environment available to a computational component.

Official structure:

context CreditContext {
    applicant: Applicant;
    jurisdiction: String;
    transaction_history: List<Transaction>;
}

A context may contain typed fields and explicitly defined constraints.

Context lifetime and access boundaries must be enforced by the runtime.

Indentation does not establish context membership. Braces establish membership.

9. EVIDENCE DECLARATIONS

Evidence is a first-class language construct.

Official structure:

evidence IdentityEvidence {
    source: String;
    verified: Bool;
    observed_at: String;
    provenance: String;
    integrity: String;
}

Evidence declarations must support identifiable metadata and typed content.

The following distinctions must remain explicit:

- Source identity.
- Provenance.
- Observation metadata.
- Integrity.
- Validation status.
- Confidence, where meaningful.
- Classification.

Evidence existence does not establish authenticity or truth.

The runtime must preserve evidence provenance according to the applicable policies.

10. TYPE DECLARATIONS

Official structure:

type Applicant {
    id: String;
    income: Float64;
    requested_amount: Float64;
    verified: Bool;
}

The existing master specification establishes the initial primitive and composite type categories.

This syntax document does not independently redefine their type semantics.

The complete type system requires a dedicated specification.

11. AGENT DECLARATIONS

Agents are first-class computational entities.

Official structure:

agent RiskAgent {
    input: {
        applicant: Applicant;
    }

    output: {
        assessment: RiskAssessment;
    }

    memory: session;

    policy: risk_policy;

    reasoning: evaluate_risk;
}

An agent declaration may establish:

- Inputs.
- Outputs.
- State.
- Memory scope.
- Applicable policies.
- Reasoning references.
- Required capabilities.
- Executable behavior.

Executable agent behavior uses explicit blocks.

Example:

agent VerificationAgent {
    input: {
        applicant: Applicant;
    }

    output: {
        verified: Bool;
    }

    do {
        return verify_identity(applicant);
    }
}

The example illustrates source structure. It does not imply that the referenced function or verification capability is already implemented.

12. SWARM DECLARATIONS

A swarm defines a coordinated collection of agents.

Official structure:

swarm CreditAssessment {
    agents: {
        identity: IdentityAgent;
        income: IncomeAgent;
        risk: RiskAgent;
    }

    coordination: sequence;
}

The initial coordination modes remain:

- "sequence"
- "parallel"

The language must preserve typed interfaces and security boundaries between agents.

Coordination semantics require a dedicated specification.

13. REASONING DECLARATIONS

Reasoning defines an evaluation operation that consumes declared inputs and produces typed outputs.

Official structure:

reasoning evaluate_risk {
    input: {
        applicant: Applicant;
    }

    output: {
        assessment: RiskAssessment;
    }

    using: risk_policy;
}

Reasoning may be implemented through deterministic algorithms, rule engines, statistical models, machine learning models, external inference services or hybrid methods.

The syntax must not impose a mandatory dependency on a specific AI provider.

14. POLICY DECLARATIONS

Policies define enforceable constraints.

Official structure:

policy risk_policy {
    require applicant.verified == true;

    restrict action.block;

    allow action.review;
}

Conditional policy syntax:

policy fraud_guard {
    when identity.verified == false:
        deny action.approve;
}

Policy syntax does not authorize an operation merely because the source contains an "allow" declaration.

The runtime remains responsible for enforcing the applicable authorization and capability contracts.

15. DECISION DECLARATIONS

Decision is a first-class computational result.

Official structure:

decision CreditDecision {
    values: {
        approve;
        review;
        reject;
    }
}

Decision operations may be expressed as:

decide credit_result {
    input: {
        applicant: Applicant;
    }

    using: risk_policy;

    output: CreditDecision;
}

A decision must preserve its relationship with:

- Inputs.
- Relevant evidence.
- Applicable policies.
- Possible outcomes.
- Validation.
- Audit information.

A decision does not automatically authorize an external action.

This separation is mandatory.

16. ACTION DECLARATIONS

Actions represent operations that may affect external systems or controlled runtime resources.

Official structure:

action notify_applicant {
    input: {
        applicant_id: String;
        result: CreditDecision;
    }

    requires: notification.send;
}

Actions may involve:

- External API calls.
- Database operations.
- Notifications.
- File operations.
- Resource allocation.
- Controlled system interactions.

Every protected operation must require applicable authorization and runtime capability validation.

The action declaration itself does not grant permission.

17. WORKFLOW DECLARATIONS

A workflow defines an organized sequence or coordination graph of computational operations.

Official structure:

workflow credit_approval {
    input: {
        applicant: Applicant;
    }

    steps: {
        verify_identity;
        evaluate_income;
        assess_risk;
        make_decision;
    }

    output: {
        result: CreditDecision;
    }

    execution: sequence;
}

Workflows must support explicit:

- Inputs.
- Outputs.
- Steps.
- Dependencies.
- Execution mode.
- Policies.
- Error behavior.
- Resource constraints.

The workflow grammar must not imply that every listed step is automatically executable without a valid declaration and implementation.

18. AUDIT DECLARATIONS

Audit declarations establish the audit requirements for relevant computational events.

Official structure:

audit decision_audit {
    events: [
        evidence,
        decision,
        action
    ];

    retention: "configured_policy";

    integrity: "required";
}

Audit records must preserve the information necessary to reconstruct relevant execution events, subject to security and privacy requirements.

19. FUNCTIONS AND EXECUTABLE STATEMENTS

NOESIS remains a general-purpose programming language.

Its AI-native constructs do not eliminate conventional computation.

Function declarations retain the established form:

function calculate_exposure(
    amount: Float64,
    multiplier: Float64
) -> Float64 {
    return amount * multiplier;
}

Variable declarations:

let amount: Float64 = 1000.0;

var exposure: Float64 = 0.0;

const MAX_EXPOSURE: Float64 = 5000.0;

Conditional execution:

if amount > MAX_EXPOSURE {
    return false;
} else {
    return true;
}

Parallel execution:

parallel {
    verify_identity(applicant);
    verify_income(applicant);
}

Sequential execution:

sequence {
    verify_identity(applicant);
    evaluate_income(applicant);
}

The complete expression precedence, scope and mutability rules must be established in the corresponding semantic and type specifications.

20. LEXICAL RULES

20.1 Source Encoding

UTF-8 is mandatory.

20.2 Identifiers

Identifiers are case-sensitive.

The initial identifier form uses:

- Letters.
- Digits after the first character.
- Underscores.

The first character must be a letter or underscore.

20.3 Reserved Keywords

The reserved vocabulary must include the keywords established by the master specification and the complete formal grammar.

The following keyword must be added:

"intent"

The grammar and lexer must agree on the complete reserved-word set.

20.4 Comments

Single-line comments:

// This is a comment.

Block comments:

/*
    This is a block comment.
*/

Comments do not create declarations or executable statements.

20.5 Strings

Strings use double quotation marks.

Example:

goal: "Detect suspicious transactions";

Escape sequences must be recognized by the lexer.

20.6 Whitespace

Whitespace is permitted between tokens.

Spaces and indentation are formatting elements, not structural delimiters.

Newlines may separate tokens for readability, but they must not be relied upon as the only means of terminating declarations or statements.

20.7 Block Boundaries

Opening and closing braces determine the boundaries of structural blocks.

A parser must reject unbalanced blocks.

21. FORMAL GRAMMAR REQUIREMENTS

The companion file "spec/grammar.ebnf" must be revised to implement this syntax baseline.

At minimum, the grammar must satisfy these requirements:

1. Define "intent_declaration".
2. Include intent among top-level declarations.
3. Preserve the existing brace-based structure.
4. Standardize imports on "import".
5. Define semicolon termination for applicable declarations and statements.
6. Define declaration-specific block structures.
7. Define all existing top-level declaration categories.
8. Define function and constant declarations.
9. Define lexical handling of identifiers and reserved keywords.
10. Define comment and whitespace handling.
11. Prevent ambiguous statement boundaries.
12. Reject malformed blocks.
13. Reject unsupported indentation-based declaration syntax.
14. Ensure every official example is compatible with the grammar.

The EBNF must be independently reviewable and must not depend on undocumented parser behavior.

22. CONSTITUTION ALIGNMENT

"docs/constitution.md" must no longer define a competing language syntax.

It must be revised to reference the approved normative syntax and its grammar.

The following changes are mandatory:

Existing definition| Required definition
"use"| "import"
Missing intent in EBNF| Include "intent"
Partial declaration list| Align with complete top-level declaration list
Indentation-based blocks| Brace-delimited blocks
Independent syntax rules| Reference normative grammar

The constitution must not become a second, divergent grammar.

23. EXAMPLE ALIGNMENT

All official ".noe" examples must use the same normative syntax.

23.1 Fraud Detection Example

Canonical source form:

module examples.fraud_detection;

intent FraudDetection {
    goal: "Detect suspicious transactions";

    constraints: {
        require applicable_fraud_policy;
    }
}

context FraudContext {
    domain: String;
    jurisdiction: String;
}

evidence TransactionEvidence {
    source: String;
    provenance: String;
    validation: Bool;
}

agent RiskAgent {
    input: {
        transactions: List<Transaction>;
    }

    output: {
        assessment: RiskAssessment;
    }

    policy: fraud_guard;
}

decision FraudVerdict {
    values: {
        allow;
        review;
        block;
    }
}

policy fraud_guard {
    deny action.freeze_account;
}

action freeze_account {
    requires: account.freeze;
}

audit fraud_audit {
    events: [
        evidence,
        decision,
        action
    ];
}

This example establishes the intended syntax and declaration relationships.

It does not establish that the referenced types, capabilities or external integrations already exist.

23.2 Credit Approval Example

Canonical source form:

module examples.credit_approval;

intent CreditApproval {
    goal: "Assess loan eligibility";
}

context CreditContext {
    jurisdiction: String;
}

evidence ApplicantEvidence {
    source: String;
    provenance: String;
    validation: Bool;
}

decision LoanVerdict {
    values: {
        approve;
        review;
        reject;
    }
}

workflow credit_approval {
    input: {
        applicant: Applicant;
    }

    steps: {
        verify_identity;
        evaluate_income;
        assess_risk;
        make_decision;
    }

    output: {
        result: LoanVerdict;
    }

    execexecution: sequence;
}

Both examples must be validated against the same official grammar.
24. SYNTAX ACCEPTANCE CRITERIA
Syntax closure requires all of the following:
Structural requirements
[ ]
One official source syntax.
[ ]
Brace-delimited structural blocks.
[ ]
Explicit statement termination.
[ ]
No competing indentation-based syntax.
[ ]
Case-sensitive identifiers.
[ ]
Defined lexical rules.
[ ]
Defined comments and whitespace.
[ ]
Defined reserved keywords.

Declaration requirements
[ ]
Intent declaration.
[ ]
Module declaration.
[ ]
Import declaration.
[ ]
Type declaration.
[ ]
Context declaration.
[ ]
Evidence declaration.
[ ]
Agent declaration.
[ ]
Swarm declaration.
[ ]
Reasoning declaration.
[ ]
Policy declaration.
[ ]
Workflow declaration.
[ ]
Decision declaration.
[ ]
Action declaration.
[ ]
Audit declaration.
[ ]
Function declaration.
[ ]
Constant declaration.

Consistency requirements
[ ]
Master specification aligned.
[ ]
Formal EBNF aligned.
[ ]
Constitution aligned.
[ ]
README aligned.
[ ]
Fraud detection example aligned.
[ ]
Credit approval example aligned.
Verification requirements
[ ]
Valid syntax examples.
[ ]
Invalid syntax examples.
[ ]
Malformed block tests.
[ ]
Invalid import tests.
[ ]
Missing terminator tests.
[ ]
Unknown keyword tests.
[ ]
Missing intent declaration tests.
[ ]
Parser rejection of unsupported syntax.

25. VERSIONING AND CHANGE CONTROL

This document establishes version 0.1.0 as the initial proposed syntax closure baseline.
Changes must be version-controlled.
The following changes require explicit specification review:
Changing block delimiters.
Changing declaration structure.
Changing keyword identity.
Changing import syntax.
Changing statement termination.
Changing intent structure.
Introducing a competing syntax.
Breaking source compatibility.
No implementation may silently change the normative syntax.

26. DEVELOPMENT SEQUENCE

The next technical steps are:
STEP 1 — Approve Syntax Baseline
Approve this document as the normative syntax direction.
STEP 2 — Update Formal Grammar
Revise spec/grammar.ebnf to implement the approved syntax.
STEP 3 — Update Constitution
Align docs/constitution.md with the normative grammar.
STEP 4 — Update Examples
Rewrite both .noe examples.
STEP 5 — Update README
Ensure the public example reflects the official syntax.
STEP 6 — SCreate automated positive and negative grammar verification.
STEP 7 — Semantic Specification
Begin the formal semantic and type-system closure.
NXC implementation must not be declared conformant before the grammar and semantic contracts are sufficiently established.

27. FINAL TECHNICAL POSITIONyntax Verification

NOESIS will retain its identity as an AI-Native Cognitive Systems Programming Language.
The language will combine conventional computation with native constructs for intent, evidence, agents, reasoning, decisions, policies, workflows, memory and controlled actions.
The official syntax direction is:
Brace-based structural blocks.
Explicit statement termination.
First-class intent declarations.
import as the official import keyword.
One consistent formal grammar.
No competing indentation-based syntax.
This establishes a coherent foundation for the next stages of NOESIS development.
The syntax must be closed before compiler implementation begins.

