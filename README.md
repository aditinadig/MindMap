# MindMap

## Project Overview
A visual knowledge-building tool that helps users create **structured mind maps**.  
Each node represents a **domain or concept** and can contain definitions, functions, characteristics, examples, images, and relationships to other nodes.

The goal is to help users **think in connections**, not just notes.

---

## Core User Capabilities

### 1. Create Domain Nodes (Structured Knowledge Cards)
Each node can contain:
- **Title** (e.g., React, Hashing, Lean Manufacturing)
- **Short definition**
- **Functions / Characteristics** (bullet list)
- **Examples** (bullet list)
- **Images** (upload / paste / drag & drop)
- Optional metadata:
  - Tags
  - Difficulty level
  - Reference links

---

### 2. Build Relationships Between Nodes
Users can connect nodes and define:
- Relationship type (e.g., *is a*, *part of*, *depends on*, *similar to*)
- Optional label text
- Optional strength (weak / medium / strong)

This turns the mind map into a **knowledge graph**, not just a diagram.

---

### 3. Group Nodes
Two grouping styles:
- **Visual clusters**: draw a box around related nodes and name the group
- **Logical collections**: folders or categories in a sidebar

Useful for separating domains like Frontend, Networking, Manufacturing, etc.

---

### 4. Visual & Interaction Features
- Drag-and-drop nodes
- Pan and zoom canvas
- Search nodes
- Undo / redo
- Autosave

---

## Data Model

### Node
- id
- title
- definition
- characteristics[]
- examples[]
- images[]
- position { x, y }
- style { color, icon }

### Edge
- id
- fromNodeId
- toNodeId
- relationshipType
- label
- style

### Group
- id
- title
- nodeIds[]
- style
- position + size

### Board (Mind Map)
- id
- title
- nodes[]
- edges[]
- groups[]
- owner
- permissions (private / shared)

---

## UI Layout

### Left Sidebar
- Boards list
- Search
- Create node button
- Filters / tags

### Center Canvas
- Nodes and connections
- Group boxes
- Zoom, pan, drag

### Right Panel
- Node editor
- Edge editor
- Image upload
- Metadata editing

Editing happens in the side panel to keep the canvas clean and readable.

---

## Recommended Tech Stack

### Frontend
- React + TypeScript
- React Flow (nodes, edges, zoom, drag)
- Tailwind CSS
- Zustand or similar state manager

### Backend (optional, later)
- Supabase (auth, database, image storage)
  or
- FastAPI / Node.js + PostgreSQL + object storage

---

## MVP Scope (7–10 Days)

1. Create board
2. Add basic node (title + definition)
3. Drag nodes on canvas
4. Connect nodes
5. Save/load board (local storage)

### Iteration Features
6. Add characteristics and examples
7. Group nodes
8. Add images
9. Export as PNG / PDF
10. Shareable links

---

## Differentiating Features (Optional)
- Node templates (Concept, Tool, Process, Person)
- Auto-layout button
- Study mode (hide/show sections)
- AI assistance:
  - Generate examples
  - Suggest related nodes
  - Convert text → mind map

---

## Vision
This project is designed to help users:
- Understand systems instead of memorizing facts
- Visualize relationships between ideas
- Build long-term conceptual clarity

