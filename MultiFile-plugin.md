
## What if I don't use the MultiFile plugin?

You could just upload the two Wednesday files individually to AQTS. This will work, but your location will be left with two separate visits, both on Wednesday. AQTS will continue to operate correctly.

But having more than one visit on any given day can confuse your organization's workflow.

You can no longer quickly answer the question of "Is the Wednesday visit approved?", since "the Wednesday visit" might not be correct. You may have more than one Wednesday visit, from different source files, and each visit can have a different approval status.

So the MultiFile plugin was created by the Aquatic Informatics Applications Engineering team to reduce the chances that two Wednesday visits are created.

## Can I use MultiFile to merge new data with existing FV data?

Nope.

MultiFile can only be used when all the FV data you want to import doesn't yet exist in AQTS.

# Using the MultiFile plugin should make you a bit sad

In an ideal world, the MultiFile plugin should not be necessary. In fact, you should check your AQTS release notes to see if the "visit merge" problem has finally been solvedThe core AQTS product should contain "visit merging" logic so that field data from different products
