# 1. Write a prompt asking the same question

- **What is system design?**

System design is the process of planning how different parts of a software system work together to solve a problem at scale.

Think of it like this:

If coding is building a house,
system design is drawing the architectural blueprint before construction starts.

**In Simple Terms**

System design answers questions like:

- How will users access the system?

- Where will the data be stored?

- How will different parts communicate?

- What happens if traffic suddenly increases?

- How do we make it fast, secure, and reliable?

**Example: Designing a Simple Chat App**

If you were designing something like WhatsApp, you would think about:

- 🧑‍🤝‍🧑 Users — How do users send messages?

- 🌐 Servers — Where are messages processed?

- 🗄️ Database — Where are chats stored?

- ⚡ Performance — How do we handle millions of users?

- 🔒 Security — How do we protect messages?

**Key Parts of System Design**

Here are the main building blocks:

- Frontend – What users see and interact with

- Backend – Where logic runs

- Database – Where data is stored

- APIs – How systems talk to each other

- Infrastructure – Servers, cloud, networking

# 2. Add role instruction for at least 3 personas,

#### **(a) As a System Analyst:**

From a system analyst’s perspective, system design is:

Translating business requirements into a technical blueprint.

**A system analyst focuses on:**

- Understanding stakeholder needs

- Defining system requirements (functional & non-functional)

- Creating system flow diagrams

- Designing how components interact

- Identifying constraints and risks

**What They Care About:**

- Does the system solve the business problem?

- Are the workflows clear?

- Are edge cases covered?

- Is the solution technically feasible?

They often create:

- Use case diagrams

- Data flow diagrams

- Requirement documents

- Process models

For them, system design is about **clarity and structure before development begins.**

#### **(b) As a Database Administrator:**

From a DBA’s perspective, system design is:

Designing how data is structured, stored, secured, and optimized.

**A DBA focuses on:**

- Database schema design

- Table relationships

- Indexing strategies

- Query optimization

- Backup & recovery plans

- Data security and access control

**What They Care About:**

- Is the database normalized?

- Can it scale with millions of records?

- Are queries fast?

- Is data secure and recoverable?

For example, in a large system like Amazon, a DBA would focus heavily on:

- Order data

- User accounts

- Inventory management

- Performance under heavy traffic

For them, system design is about **data integrity, performance, and scalability.**

#### **(c) As a Product Manager**

From a Product Manager’s perspective, system design is:

Ensuring the system supports user needs and business goals.

**A Product Manager focuses on:**

- User experience

- Feature prioritization

- Business impact

- Trade-offs

- Time-to-market

**What They Care About:**

- Does this feature create value?

- Can we deliver it on time?

- Is it scalable for growth?

- What are the technical trade-offs?

For example, at Uber, a product manager thinking about system design would ask:

- How fast can drivers be matched to riders?

- What happens during peak demand?

- How do we handle surge pricing?

For them, system design is about **balancing business goals, user needs, and technical constraints.**

# 3. Compare how the answers differ.

#### **(a) System Analyst:**

- Focuses on structure and requirement

#### **(b) Database Administrator:**

- Focuses on data structure and performances

#### **(c) Product Manager:**

- Focuses on user experiences and business impact.
