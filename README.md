# 🔐 RBAC Access Control

A focused walkthrough of **Kubernetes Role-Based Access Control (RBAC)** — exploring roles, bindings, and user permissions in the cluster.

---

## 📘 Overview

**Goal:** Understand and visualize how RBAC manages access in a Kubernetes cluster.  
We’ll inspect existing roles, analyze bindings, and create new ones for a user.

---

## 🔍 Step 1 – Viewing Existing Roles

**Getting an overview of all roles currently defined in the cluster.**

<br><br>

<p align="center">
  <img width="1070" height="705" alt="RBAC roles" src="https://github.com/user-attachments/assets/3e4226fc-45f0-4bf0-8061-2189c292606c" />
</p>

<br><br>

---

## 🧩 Step 2 – Inspecting Kube-Proxy Permissions

**Checking Kube-Proxy’s Role and RoleBindings to see which actions it’s allowed to perform.**

<br><br>

<p align="center">
  <img width="801" height="356" alt="kube-proxy rolebinding" src="https://github.com/user-attachments/assets/af467f1b-f63e-49fd-9f5b-ec26686b86bc" />
</p>

<br><br>

---

## 🧑‍💻 Step 3 – Creating a New User

**Generating a new user certificate and key to simulate a new cluster user.**

<br><br>

<p align="center">
  <img width="373" height="201" alt="user cert" src="https://github.com/user-attachments/assets/1e35eb49-e0f0-4fcc-81f4-72ecc825bb61" />
</p>

<br><br>

---

## 🚫 Step 4 – Verifying Access Denial

**Initially, the new user cannot perform any action within the cluster.**

<br><br>

<p align="center">
  <img width="973" height="48" alt="no access" src="https://github.com/user-attachments/assets/006a3665-0b0d-49a4-82ee-f95b0a95d383" />
</p>

<br><br>

---

## ⚙️ Step 5 – Granting Permissions

**We start by giving the user basic verbs (actions) using a custom Role and RoleBinding.**

### 🧱 Creating a Role

<br><br>

<p align="center">
  <img width="632" height="42" alt="create role" src="https://github.com/user-attachments/assets/aac68a9b-b64e-4103-bf3d-03ce4713e2c3" />
</p>

<br><br>

### 🔗 Creating a RoleBinding

<br><br>

<p align="center">
  <img width="673" height="44" alt="create rolebinding" src="https://github.com/user-attachments/assets/9c7a7eca-3f46-4f49-a27e-085e84201a5a" />
</p>

<br><br>

---

## 🧾 Step 6 – Managing Roles via YAML

**Finally, we configure roles declaratively using YAML for better version control and reproducibility.**

<br><br>

<p align="center">
  <img width="635" height="407" alt="yaml configuration" src="https://github.com/user-attachments/assets/a2d5034e-8e92-49b1-8d07-25508863095e" />
</p>

<br><br>

---

## 🧠 Key Takeaways

- RBAC allows fine-grained control over **who can do what** in the cluster.  
- Roles define **verbs** and **resources**; RoleBindings attach them to users or groups.  
- Managing roles via YAML ensures consistent and auditable permissions across environments.  
