# Best Practices for UX/Service Designers

Best practices for Figma organization, USWDS design kit usage, OOUX/ORCA methodology, and service blueprints.

**Last Updated:** 2026-01-27

---

## Figma Organization

### File Naming Conventions

Use consistent, descriptive names that help team members locate files quickly.

**Recommended pattern:** `[Project] – [Type] – [Feature] (version)`

| Example | Purpose |
|---------|---------|
| `SafetyNet – DS` | Design system library |
| `SafetyNet – Wireframes – Income Verification` | Wireframes for a feature |
| `SafetyNet – UI – Application Flow v2` | High-fidelity mockups |
| `SafetyNet – Prototype – Eligibility Screener` | Interactive prototype |
| `SafetyNet – Research – User Interviews` | Research artifacts |

**Avoid:** Generic names like "Design Copy New 2 FINAL" or "Screen 1"

### Component Naming

Use slash-separated naming to create hierarchical organization in the assets panel:

```
Button / Primary / Default
Button / Primary / Hover
Button / Primary / Disabled
Button / Secondary / Default
Icon / Navigation / Menu
Icon / Navigation / Close
Form / Input / Text / Default
Form / Input / Text / Error
```

**Benefits:**
- Components group logically in the assets panel
- Easy to find related variants
- Clear relationship between states

### Page Structure Within Files

Organize pages within a Figma file to separate concerns:

```
📄 Cover (thumbnail + metadata)
📄 Components (local components for this file)
📄 Wireframes
📄 Design – Desktop
📄 Design – Mobile
📄 Prototype Flows
📄 Archive (old iterations, kept for reference)
```

**Don't mix** wireframes, final UI, and prototypes on the same page—it creates confusion about what's current.

### Layer Naming

- Use descriptive names: `Header Nav` not `Frame 47`
- Use consistent casing: camelCase or kebab-case, pick one
- Name auto-layout frames by their content: `Card Stack` not `Auto Layout 3`
- Avoid abbreviations unless widely understood

### Team Libraries

| Library Type | Contents | Publish To |
|--------------|----------|------------|
| **Foundation** | Colors, typography, spacing, icons | All projects |
| **Components** | Buttons, inputs, cards, navigation | All projects |
| **Patterns** | Common layouts, form sections | Project-specific |

**Tips:**
- Publish only stable, reviewed components to team libraries
- Use branches for work-in-progress component updates
- Document components with descriptions and usage notes

---

## USWDS Design Kit

### Getting Started

The USWDS team provides an official Figma design kit with 42+ components built using USWDS design tokens.

| Resource | Link |
|----------|------|
| USWDS Design Kit Beta | https://www.figma.com/community/file/1440921849343185329/uswds-design-kit-beta |
| USWDS Design System (Truss) | https://www.figma.com/community/file/836611771720754351/u-s-web-design-system-uswds |
| Getting Started for Designers | https://designsystem.digital.gov/documentation/getting-started-for-designers/ |

### Why Use USWDS

- **Accessibility built-in**: Components meet WCAG 2.0 AA and Section 508
- **Consistency with code**: Developers use the same component library
- **Legal compliance**: Meets 21st Century IDEA requirements
- **Mobile-friendly**: Responsive components out of the box

### Form Design with USWDS

Follow these accessibility-first form design practices:

| Practice | Why |
|----------|-----|
| **Vertical layouts** | Easier to scan for users with limited vision |
| **Group related fields** | Use fieldsets with legends for screen readers |
| **Mark required fields** | Red asterisk (*) with explanatory text |
| **Avoid disabled states** | Low contrast, not focusable, poor screen reader support |
| **Keep HTML order = visual order** | Screen readers follow HTML, not CSS |

**Instead of disabled states:** Keep form elements enabled, provide contextual helper text, and show helpful error messages.

### Customizing USWDS

If you customize USWDS components:
- Review the "Accessibility" section in the USWDS documentation for that component
- Test with screen readers (VoiceOver, NVDA)
- Maintain color contrast ratios (4.5:1 for normal text, 3:1 for large text)
- Document deviations from standard USWDS in your design system

---

## OOUX and ORCA Methodology

OOUX (Object-Oriented UX) is a methodology that aligns design with how users naturally think—in objects, not actions.

### Why OOUX?

- **Matches mental models**: Users think in nouns (documents, applications, accounts), not verbs
- **Aligns with development**: Developers also think in objects (entities, models, resources)
- **Reduces miscommunication**: Creates shared vocabulary across UX, content, and engineering
- **Scales for complexity**: Breaks complex systems into manageable, understandable pieces

### The ORCA Process

ORCA is a 15-step framework for applying OOUX. The four main phases:

```
┌─────────────────────────────────────────────────────────────────┐
│  O - Objects         Identify the nouns in your system         │
├─────────────────────────────────────────────────────────────────┤
│  R - Relationships   Map how objects connect to each other     │
├─────────────────────────────────────────────────────────────────┤
│  C - CTAs            Define what users DO with each object     │
├─────────────────────────────────────────────────────────────────┤
│  A - Attributes      Detail what each object is made of        │
└─────────────────────────────────────────────────────────────────┘
```

### Step 1: Objects (Noun Foraging)

Review research artifacts and extract all the **nouns** users mention:

**Sources to mine:**
- User interview transcripts
- Support tickets
- Existing documentation
- Competitor products
- Stakeholder requirements

**Group similar nouns:**
```
Application, Submission, Request, Case → "Application"
Document, File, Attachment, Upload → "Document"
```

**Identify core objects** (usually 5-15 for a product):
- Application
- Applicant
- Document
- Benefit
- Case Worker

### Step 2: Relationships

Map how objects relate to each other with cardinality:

```
┌─────────────┐         ┌─────────────┐
│  Applicant  │ 1 ──── * │ Application │
└─────────────┘         └─────────────┘
      │                       │
      │ 1                     │ *
      │                       │
      ▼ *                     ▼ *
┌─────────────┐         ┌─────────────┐
│  Document   │ * ──── * │   Benefit   │
└─────────────┘         └─────────────┘

Key: 1 = one, * = many
```

**Questions to answer:**
- Can an Applicant have multiple Applications?
- Does a Document belong to an Application or an Applicant?
- What's the relationship between Benefits and Applications?

### Step 3: CTAs (Calls to Action)

For each object, list what users can **do** with it:

| Object | CTAs |
|--------|------|
| Application | Create, Edit, Submit, Withdraw, View Status |
| Document | Upload, Download, Delete, Replace |
| Applicant | Register, Update Profile, Reset Password |
| Benefit | View Details, Calculate Eligibility, Enroll |

**Consider user roles:** Different users may have different CTAs for the same object (applicant vs. case worker).

### Step 4: Attributes

Detail what makes up each object:

```
Application
├── applicationId (system-generated)
├── status (draft, submitted, under review, approved, denied)
├── submittedDate
├── applicant (reference to Applicant)
├── documents (reference to Documents[])
├── programType
├── householdSize
└── annualIncome
```

### The Object Map

The final output is an **Object Map**—a visual artifact that shows:
- All objects and their attributes
- Relationships between objects
- CTAs for each object

| Resource | Link |
|----------|------|
| OOUX Quick Start | https://ooux.com/resources/quickstart |
| Miro ORCA Template | https://miro.com/templates/ooux-orca-process/ |
| Figma ORCA Template | https://www.figma.com/community/file/1184428250626254821/orca-object-map-template-ooux |
| Object-Oriented UX Article | https://alistapart.com/article/object-oriented-ux/ |

### OOUX Best Practices

- **Start early**: Do ORCA before wireframes, not after
- **Include developers**: They'll validate the data model alignment
- **Use research**: Ground objects in user language, not internal jargon
- **Iterate**: Refine the object map as you learn more
- **Share widely**: The object map is a communication tool for the whole team

---

## Service Blueprints

Service blueprints visualize the end-to-end service experience, showing both customer-facing and behind-the-scenes processes.

### Blueprint Components

```
┌─────────────────────────────────────────────────────────────────┐
│                    Physical Evidence                            │
│        (what the user sees: screens, emails, documents)         │
├─────────────────────────────────────────────────────────────────┤
│                    Customer Actions                             │
│          (steps the user takes through the service)             │
├───────────────────── Line of Interaction ───────────────────────┤
│                    Frontstage Actions                           │
│       (staff/system actions visible to the customer)            │
├───────────────────── Line of Visibility ────────────────────────┤
│                    Backstage Actions                            │
│         (staff actions hidden from the customer)                │
├──────────────────── Line of Internal Interaction ───────────────┤
│                    Support Processes                            │
│      (systems, policies, tools that enable the service)         │
└─────────────────────────────────────────────────────────────────┘
```

### When to Create a Blueprint

- Designing a new service end-to-end
- Diagnosing pain points in an existing service
- Aligning cross-functional teams on how a service works
- Identifying automation or improvement opportunities

### Best Practices

| Practice | Description |
|----------|-------------|
| **Limit scope** | One blueprint per core service—don't combine multiple services |
| **Ground in research** | Use real data: workflow records, customer feedback, support logs |
| **Collaborate cross-functionally** | Include content, engineering, operations, support |
| **Balance detail and clarity** | Capture essence without overwhelming—you can create detailed sub-blueprints |
| **Make it actionable** | Use the blueprint to drive decisions, not just document |
| **Keep it updated** | Review when service offerings or customer expectations change |

### Blueprint Example Structure

For an application submission service:

| Phase | Customer Action | Frontstage | Backstage | Support Process |
|-------|----------------|------------|-----------|-----------------|
| **Start** | Visits website | Landing page loads | - | CMS, CDN |
| **Eligibility** | Answers screener questions | Screener form | Eligibility rules engine | Rules database |
| **Apply** | Fills out application | Form with validation | Draft saved to DB | Application API |
| **Submit** | Clicks submit | Confirmation screen | Application queued | Queue system |
| **Review** | Waits | Status emails | Case worker reviews | Case management system |
| **Decision** | Receives decision | Decision letter | Benefits enrolled | Benefits system |

### Tools for Service Blueprints

| Tool | Notes |
|------|-------|
| **Miro** | Collaborative, good for workshops |
| **Figma/FigJam** | Keeps blueprints near designs |
| **Lucidchart** | Structured diagramming |
| **Physical sticky notes** | Best for initial workshops |

---

## Design Tokens and Developer Handoff

### What Are Design Tokens?

Design tokens are the smallest pieces of your design system—colors, spacing, typography, shadows—stored as named values that can be used in both design and code.

```
Token Name              Value           Usage
─────────────────────────────────────────────────────
color.primary.base      #0050d8         Primary buttons, links
color.primary.dark      #1a4480         Primary button hover
spacing.md              16px            Standard padding
font.size.body          16px            Body text
border.radius.md        4px             Card corners
```

### Tokens Studio Workflow

Use Tokens Studio to sync tokens between Figma and code:

```
Figma (Tokens Studio plugin)
    ↓ Sync to GitHub
tokens.json (single source of truth)
    ↓ Style Dictionary / build pipeline
CSS variables / Tailwind config / USWDS overrides
```

| Resource | Link |
|----------|------|
| Tokens Studio | https://tokens.studio/ |
| Tokens Studio GitHub Plugin | https://github.com/tokens-studio/figma-plugin |

### Handoff Best Practices

| Practice | Why |
|----------|-----|
| **Use Figma Dev Mode** | Developers can inspect designs, copy CSS, see spacing |
| **Annotate interactions** | Document hover states, transitions, edge cases |
| **Link to documentation** | Reference USWDS component docs for standard components |
| **Provide responsive specs** | Show how designs adapt across breakpoints |
| **Include real content** | Pull from Contentful so devs see actual text lengths |

---

## Resources

### Figma
- [Figma Best Practices](https://www.figma.com/best-practices/)
- [Components, Styles, and Libraries](https://www.figma.com/best-practices/components-styles-and-shared-libraries/)
- [Team, Project, and File Organization](https://www.figma.com/best-practices/team-file-organization/)
- [Name and Organize Components](https://help.figma.com/hc/en-us/articles/360038663994-Name-and-organize-components)

### USWDS
- [Getting Started for Designers](https://designsystem.digital.gov/documentation/getting-started-for-designers/)
- [Form Component](https://designsystem.digital.gov/components/form/)
- [Accessible Design Using USWDS](https://www.section508.gov/develop/accessible-design-using-uswds/)

### OOUX/ORCA
- [What is OOUX](https://ooux.com/what-is-ooux)
- [Introducing ORCA](https://ooux.com/resources/introducing-orca-the-third-diamond-in-your-ux-process)
- [OOUX Quick Start](https://ooux.com/resources/quickstart)

### Service Design
- [Service Blueprint Tool](https://servicedesigntools.org/tools/service-blueprint)
- [Service Blueprint Best Practices](https://www.emergeagency.com/insights/detail/service-design-blueprint-best-practices-examples/)

---

## Getting Started Checklist

- [ ] Establish Figma file and component naming conventions
- [ ] Set up team library structure (foundations, components, patterns)
- [ ] Import and customize USWDS Design Kit
- [ ] Train team on OOUX/ORCA methodology
- [ ] Create Object Map for primary product/service
- [ ] Conduct vocabulary alignment workshop with Content and Engineering
- [ ] Create service blueprint for core user journey
- [ ] Set up Tokens Studio for design-to-code token sync
- [ ] Document handoff process with Front-End team
