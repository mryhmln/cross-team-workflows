# Best Practices for UX/Service Designers

**Last Updated:** 2026-01-27

This document is organized by common tasks. Jump to the section that matches what you're trying to do:

| I need to... | Go to |
|--------------|-------|
| Understand a service end-to-end | [Mapping a Service](#mapping-a-service-end-to-end) |
| Define the objects users interact with | [Defining System Objects](#defining-system-objects-ooux) |
| Set up my Figma workspace | [Organizing Figma](#organizing-your-figma-workspace) |
| Design accessible forms | [Designing Forms](#designing-accessible-forms) |
| Build a design system | [Building a Design System](#building-a-design-system) |
| Hand off designs to developers | [Developer Handoff](#handing-off-to-developers) |

---

## Mapping a Service End-to-End

**Use when:** Designing a new service, diagnosing pain points, or aligning cross-functional teams.

### What is a Service Blueprint?

A service blueprint visualizes the entire service experience—what users see and do, plus the behind-the-scenes processes that support them.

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

### Example: Application Submission Service

| Phase | Customer Action | Frontstage | Backstage | Support Process |
|-------|----------------|------------|-----------|-----------------|
| **Start** | Visits website | Landing page | - | CMS, CDN |
| **Eligibility** | Answers screener | Screener form | Rules engine | Rules database |
| **Apply** | Fills application | Form validation | Draft saved | Application API |
| **Submit** | Clicks submit | Confirmation | Queued | Queue system |
| **Review** | Waits | Status emails | Case worker reviews | Case management |
| **Decision** | Gets decision | Decision letter | Benefits enrolled | Benefits system |

### Best Practices

| Do | Don't |
|----|-------|
| One blueprint per service | Combine multiple services in one |
| Ground in real data (logs, feedback) | Make assumptions without research |
| Include cross-functional stakeholders | Create in isolation |
| Keep it actionable | Let it become shelfware |
| Update when service changes | Treat as a one-time artifact |

### Tools

| Tool | Best for |
|------|----------|
| **Miro** | Collaborative workshops |
| **Figma/FigJam** | Keeping blueprints near designs |
| **Physical sticky notes** | Initial discovery sessions |

### Resources

- [Service Blueprint Tool](https://servicedesigntools.org/tools/service-blueprint)
- [Service Blueprint Best Practices](https://www.emergeagency.com/insights/detail/service-design-blueprint-best-practices-examples/)

---

## Defining System Objects (OOUX)

**Use when:** Starting a new product/feature, aligning with developers on data models, or creating shared vocabulary.

### What is OOUX?

Object-Oriented UX (OOUX) defines the **objects** users interact with before designing screens. This aligns UX with how users think (in nouns) and how developers build (in entities).

### The ORCA Process

| Step | What You Do | Output |
|------|-------------|--------|
| **O - Objects** | Extract nouns from research | List of core objects |
| **R - Relationships** | Map how objects connect | Relationship diagram |
| **C - CTAs** | Define actions per object | Action list by object |
| **A - Attributes** | Detail object properties | Attribute list |

### Step 1: Objects (Noun Foraging)

Mine research artifacts for nouns:
- User interview transcripts
- Support tickets
- Existing documentation
- Stakeholder requirements

Group similar nouns:
```
Application, Submission, Request, Case → "Application"
Document, File, Attachment, Upload → "Document"
```

Identify 5-15 core objects for your product.

### Step 2: Relationships

Map cardinality between objects:

```
┌─────────────┐         ┌─────────────┐
│  Applicant  │ 1 ──── * │ Application │
└─────────────┘         └─────────────┘
      │                       │
      │ 1                     │ *
      ▼ *                     ▼ *
┌─────────────┐         ┌─────────────┐
│  Document   │ * ──── * │   Benefit   │
└─────────────┘         └─────────────┘
```

### Step 3: CTAs (Calls to Action)

List what users do with each object:

| Object | CTAs |
|--------|------|
| Application | Create, Edit, Submit, Withdraw, View Status |
| Document | Upload, Download, Delete, Replace |
| Benefit | View Details, Calculate Eligibility, Enroll |

Consider different user roles (applicant vs. case worker).

### Step 4: Attributes

Define what each object contains:

```
Application
├── applicationId
├── status (draft, submitted, approved, denied)
├── submittedDate
├── applicant (→ Applicant)
├── documents (→ Document[])
└── householdSize
```

### Best Practices

| Do | Don't |
|----|-------|
| Do ORCA before wireframes | Retrofit objects after designing |
| Include developers | Create in a silo |
| Use user language | Use internal jargon |
| Iterate as you learn | Treat as fixed |

### Templates

| Template | Link |
|----------|------|
| Miro ORCA Template | https://miro.com/templates/ooux-orca-process/ |
| Figma ORCA Template | https://www.figma.com/community/file/1184428250626254821 |

### Resources

- [OOUX Quick Start](https://ooux.com/resources/quickstart)
- [What is OOUX](https://ooux.com/what-is-ooux)
- [Object-Oriented UX (A List Apart)](https://alistapart.com/article/object-oriented-ux/)

---

## Organizing Your Figma Workspace

**Use when:** Setting up a new project, onboarding team members, or improving team collaboration.

### File Naming

**Pattern:** `[Project] – [Type] – [Feature] (version)`

| Example | Type |
|---------|------|
| `SafetyNet – DS` | Design system |
| `SafetyNet – Wireframes – Income Verification` | Wireframes |
| `SafetyNet – UI – Application Flow v2` | High-fidelity |
| `SafetyNet – Prototype – Eligibility Screener` | Prototype |
| `SafetyNet – Research – User Interviews` | Research |

**Avoid:** "Design Copy New 2 FINAL", "Screen 1"

### Page Structure

Organize pages within a file:

```
📄 Cover (thumbnail + metadata)
📄 Components (local to this file)
📄 Wireframes
📄 Design – Desktop
📄 Design – Mobile
📄 Prototype Flows
📄 Archive (old iterations)
```

Don't mix wireframes, final UI, and prototypes on the same page.

### Component Naming

Use slash-separated names for hierarchy:

```
Button / Primary / Default
Button / Primary / Hover
Button / Secondary / Default
Form / Input / Text / Default
Form / Input / Text / Error
Icon / Navigation / Menu
```

### Layer Naming

| Do | Don't |
|----|-------|
| `Header Nav` | `Frame 47` |
| `Card Stack` | `Auto Layout 3` |
| Consistent casing | Mixed styles |

### Resources

- [Figma Best Practices](https://www.figma.com/best-practices/)
- [Team, Project, and File Organization](https://www.figma.com/best-practices/team-file-organization/)
- [Name and Organize Components](https://help.figma.com/hc/en-us/articles/360038663994)

---

## Designing Accessible Forms

**Use when:** Creating any form interface, especially for government services.

### Use the USWDS Design Kit

The U.S. Web Design System provides accessible, Section 508-compliant components.

| Resource | Link |
|----------|------|
| USWDS Design Kit Beta | https://www.figma.com/community/file/1440921849343185329 |
| USWDS (Truss version) | https://www.figma.com/community/file/836611771720754351 |
| Getting Started | https://designsystem.digital.gov/documentation/getting-started-for-designers/ |

### Form Layout Best Practices

| Do | Why |
|----|-----|
| **Use vertical layouts** | Easier to scan for users with limited vision |
| **Group related fields** | Fieldsets + legends help screen readers |
| **Mark required fields** | Red asterisk (*) with explanatory text |
| **Match HTML order to visual order** | Screen readers follow HTML |

### Avoid Disabled States

Disabled form elements have:
- Low color contrast
- No screen reader feedback
- Can't receive keyboard focus

**Instead:** Keep elements enabled, show contextual help text, and provide clear error messages.

### Customizing USWDS

If you modify standard components:
- Check the "Accessibility" section in USWDS docs
- Test with VoiceOver and NVDA
- Maintain contrast ratios (4.5:1 normal text, 3:1 large text)
- Document deviations

### Resources

- [Form Component (USWDS)](https://designsystem.digital.gov/components/form/)
- [Accessible Design Using USWDS](https://www.section508.gov/develop/accessible-design-using-uswds/)

---

## Building a Design System

**Use when:** Creating reusable components, syncing design with code, or scaling design across products.

### Team Library Structure

| Library | Contents | Scope |
|---------|----------|-------|
| **Foundations** | Colors, typography, spacing, icons | All projects |
| **Components** | Buttons, inputs, cards, navigation | All projects |
| **Patterns** | Common layouts, form sections | Project-specific |

**Tips:**
- Only publish stable, reviewed components
- Use branches for work-in-progress
- Add descriptions and usage notes to components

### Design Tokens

Tokens are named values (colors, spacing, typography) that work in both Figma and code.

```
Token                   Value         Usage
───────────────────────────────────────────────
color.primary.base      #0050d8       Primary buttons
color.primary.dark      #1a4480       Button hover
spacing.md              16px          Standard padding
border.radius.md        4px           Card corners
```

### Tokens Studio Workflow

Sync tokens between Figma and code:

```
Figma (Tokens Studio plugin)
    ↓ Sync to GitHub
tokens.json (source of truth)
    ↓ Style Dictionary
CSS variables / Tailwind / USWDS overrides
```

| Tool | Link |
|------|------|
| Tokens Studio | https://tokens.studio/ |
| GitHub Plugin | https://github.com/tokens-studio/figma-plugin |

### Resources

- [Components, Styles, and Libraries](https://www.figma.com/best-practices/components-styles-and-shared-libraries/)

---

## Handing Off to Developers

**Use when:** Designs are ready for implementation.

### Use Figma Dev Mode

Dev Mode lets developers:
- Inspect spacing and dimensions
- Copy CSS properties
- See component structure
- Access design tokens

### What to Document

| Item | How |
|------|-----|
| **All states** | Show default, hover, focus, error, loading on same page |
| **Responsive behavior** | Desktop, tablet, mobile variants |
| **Interactions** | Prototype flows or written annotations |
| **Edge cases** | Empty states, error states, max content |
| **Accessibility** | Focus order, ARIA needs, keyboard behavior |

### Handoff Checklist

For each screen or component:

- [ ] All visual states documented
- [ ] Responsive behavior specified
- [ ] Uses design tokens (not hard-coded values)
- [ ] Accessibility requirements noted
- [ ] Linked to design system library
- [ ] Real content from Contentful (not lorem ipsum)

### Annotation Tips

| Do | Don't |
|----|-------|
| Document hover/focus states | Assume developers will guess |
| Note keyboard interactions | Focus only on mouse behavior |
| Link to USWDS component docs | Re-explain standard components |
| Show responsive breakpoints | Design only for desktop |

---

## Getting Started Checklist

### If you're mapping a service:
- [ ] Create service blueprint for core journey
- [ ] Include cross-functional stakeholders
- [ ] Document pain points and opportunities

### If you're defining system structure:
- [ ] Train team on OOUX/ORCA
- [ ] Create Object Map
- [ ] Conduct vocabulary alignment with Content and Engineering

### If you're setting up Figma:
- [ ] Establish file naming conventions
- [ ] Set up team library structure
- [ ] Import USWDS Design Kit

### If you're building a design system:
- [ ] Set up Tokens Studio
- [ ] Define token naming conventions
- [ ] Create component documentation standards

### If you're preparing for handoff:
- [ ] Document handoff process with Front-End team
- [ ] Create annotation standards
- [ ] Establish design review cadence
