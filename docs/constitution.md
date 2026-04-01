Program         := ModuleDecl? ImportDecl* TopLevelDecl+

ModuleDecl      := "module" QualifiedName
ImportDecl      := "use" QualifiedName ("as" Identifier)?

TopLevelDecl    :=
      IntentDecl
    | ContextDecl
    | TypeDecl
    | EvidenceDecl
    | AgentDecl
    | SwarmDecl
    | ReasoningDecl
    | DecisionDecl
    | PolicyDecl
    | ActionDecl
    | AuditDecl

IntentDecl      := "intent" Identifier ":" Block
DecisionDecl    := "decision" Identifier ":" Block
