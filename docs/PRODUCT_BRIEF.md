# Product Brief

## Problem
AI coding tools can generate code and propose security fixes, but developers need evidence that a reported vulnerability is real and that a patch removes the vulnerable behavior without breaking expected functionality.

## Product
VERIQON independently verifies security claims through repeatable checks and produces evidence-backed results. It is not a generic chatbot. An LLM's opinion is not proof.

## Initial users
Developers reviewing AI-generated code, security engineers validating proposed fixes, and small engineering teams needing repeatable verification records.

## MVP journey
1. User supplies a bounded code sample, vulnerability description, and optional patched version.
2. VERIQON validates inputs and records hashes.
3. A workflow selects an approved check.
4. The check runs only in a demonstrated isolation boundary.
5. Original and patched outcomes are compared; selected regression checks run.
6. A report explains evidence, limitations, and result state.

## Non-goals
General-purpose pentesting, arbitrary public-target scanning, autonomous exploitation, claims of complete security, all-language support, and enterprise multi-tenant SaaS.

## Success
A demo user submits one supported test case, sees a reproducible outcome, inspects the evidence, and understands what the result does and does not prove.
