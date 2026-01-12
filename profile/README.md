# Exciting

We build infrastructure for agents that need to interact with real systems.

Agents are good at reasoning.  
Infrastructure, authentication, and permissions are not where you want to spend your time.

That's what we handle.

---

## What we do

Exciting provides managed MCP servers so agent developers can focus on building agents instead of dealing with infrastructure, authentication, and context management.

In practice, that means:

- We run and host MCP servers for you  
- We handle authentication, credential storage, and rotation  
- We manage routing, isolation, and uptime  
- We help you control what an agent is allowed to touch  

You decide what your agent should do.  
We make sure it can do that safely and reliably.

---

## Why this exists

Once agents move beyond demos, the same problems show up quickly:

- MCP servers multiply and become infrastructure you didn't plan to run  
- Secrets end up hardcoded or shared too broadly  
- It's unclear what an agent is actually allowed to do  
- One bad prompt can mean too much access  
- Debugging agent behavior after the fact is hard  

Most teams end up building a fragile layer around their agents to deal with this.

We've been there.  
Exciting exists so you don't have to rebuild that layer yourself.

---

## Our approach

We treat agent actions like production traffic.

That means:

- Credentials are never exposed to agents  
- Access is scoped and explicit  
- Permissions are enforced centrally  
- Every action can be observed and audited  

Agents stay powerful.  
They just stop being unpredictable.

---

## What you'll find in this GitHub org

Our core platform is private.

This GitHub organization exists to:

- Share patterns and lessons learned from running agents against real systems  
- Publish examples and reference setups  
- Discuss edge cases around MCP, authentication, and agent safety  

You won't find a full product implementation here.  
You *will* find how we think about the problem.

Over time, we plan to open-source selected components where it makes sense.

---

## Who this is for

This is for people who are:

- Building agents that interact with real tools or internal systems  
- Shipping agent functionality to users or teams  
- Looking for a safer, simpler way to run MCP infrastructure  

If you're just experimenting locally or hacking on a demo, you probably don't need us yet — and that's okay.

---

## How to engage

If you're building something in this space, feel free to:

- Open an issue with a question or scenario you're unsure about  
- Share a pattern that feels fragile or awkward  
- Follow along as we publish examples and notes  

We're more interested in real problems than polished demos.

---

## A short note on the name

Agent development is exciting.  
Agent infrastructure usually isn't.

We exist to remove the boring parts so you can build the exciting ones.

—
Learn more at https://exciting.dev
