MVEL text templating is a powerful extension of the MVEL language, allowing you to take the power of MVEL and create robust, fast and human-readable templates.

## An Example Template
```
Hello, @{title} @{firstName}

We just want to tell you about our wonderful new expression
language, MVEL.  Come check it out at https://github.com/tporcham/mvel.
Thanks again @{firstName}, we hope to see you soon.

-- The MVEL Team
``` 
(No, we don't spam people)

## The Docs
1. [Templating Basics](Templating+Basics)
1. [Control Flow](Template+Control+Flow)
1. [Iteration](Template+Iteration)
1. [Template Registry](Template+Registry)
1. [Nested Templates](Nested+Templates)
1. [How-to Integrate](How+to+Integrate+Templates)

Still stuck? [TemplateConfidenceTests](/tporcham/mvel/blob/master/src/test/java/org/mvel/tests/main/TemplateConfidenceTests.java) is a good place to look for examples on all of MVEL's Templating capabilities.