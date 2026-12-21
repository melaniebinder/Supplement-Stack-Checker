# Selected decisions

A selection from the project's decision log: what I chose, what I chose it over, and why.

## Product

### Start with "check my stack", not "build me a stack"
**Over** a recommendation quiz.
**Why:** It works on what people already do, needs little personal data, and is useful in under a minute. Suggestions come once the tool has shown it is rigorous.

### Lead with "Do you actually need this?"
**Over** positioning the product as an interaction checker.
**Why:** My market review found that stack checking is becoming common. Telling people what they don't need is rare, and it is what I wished I'd had.

### Food and habits first is a rule, not a setting
**Over** letting users skip straight to supplements.
**Why:** It matches public-health guidance, and a rule that can be tested doesn't wear away over time.
**Trade-off:** Some people may find it preachy. I'd test the tone, not drop the order.

### No product sales or affiliate links
**Over** affiliate revenue.
**Why:** If a recommendation earns money, people can't trust it, and trust is the product.

### Be direct about evidence, never about stopping
**Over** soft hedging such as "you might consider".
**Why:** The market is full of vague, hopeful copy. The limit: the app never tells anyone to stop something, and stays quiet when the reason is "my doctor told me to".

### A daily schedule, not a list of warnings
**Over** showing each timing conflict separately.
**Why:** Warnings tell you what's wrong. A schedule tells you what to do, and it's easy to show a pharmacist.

## Evidence and safety

### No AI-generated facts
**Over** letting a language model answer interaction questions.
**Why:** Models can invent interactions and citations, which is unacceptable in health. A model may explain a reviewed record, never create one.

### Store the quote, not just the citation
**Over** a list of references.
**Why:** A citation shows where to look. A stored quote shows what the source says, and software can check that it's really there.

### No verified source means the claim goes
**Over** keeping plausible but unsupported content.
**Why:** When I checked every record against its source, one popular rule had no support and was removed, and seven records were downgraded. Fish oil lost its bleeding warning because a large trial found no excess bleeding at 1 g a day.

### Show a habit only when its evidence is stronger
**Over** always suggesting one.
**Why:** It keeps "you probably don't need this" honest. Creatine for training isn't swapped, because it works. Iron never gets that message: it says to get tested, since stopping iron can harm someone who is deficient.

### Put the product rules in a validator
**Over** relying on careful reviewing.
**Why:** "Every claim has a source" is only credible if a change that breaks it can't be merged.

## Design and technology

### An editorial look
**Over** a clinical navy-and-white look and a monochrome lab-report look. I built all three on the real app and compared them.
**Why:** The first version looked generic. Off-white paper, serif headlines and one accent color feel calm, and terracotta is kept for risk.

### One engine for web and iOS
**Over** a separate native app, or a website in a wrapper.
**Why:** Safety answers must never differ between platforms. Sharing the engine and data makes that true by design.

### Nothing leaves your device
**Over** accounts and a server.
**Why:** What someone takes is health information. Not collecting it lowers the barrier to trying the product and removes a risk.

### Read labels on the phone, then ask
**Over** a cloud service that reads photos.
**Why:** The iPhone already reads text on the device, so no photo is uploaded. A confirm screen shows every line, including the ones the app couldn't match.
**Trade-off:** One extra tap. Accuracy on real labels still has to be measured.
