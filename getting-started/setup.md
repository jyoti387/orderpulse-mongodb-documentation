# Getting Started with MongoDB Atlas

## 1. Overview

This guide explains how to set up the MongoDB Atlas environment for the OrderPulse project.

MongoDB Atlas is a cloud-based database service that allows users to deploy, manage, and access MongoDB databases.

## 2. Prerequisites

Before starting, ensure you have:

- A MongoDB Atlas account
- Access to a web browser
- An internet connection

## 3. Create an Atlas Organization and Project

1. Sign in to MongoDB Atlas.
2. Create an organization.
3. Create a project within the organization.
4. Open the project dashboard.

The project provides a workspace for managing database deployments and related resources.

## 4. Deploy a MongoDB Cluster

1. Navigate to the database deployment section.
2. Select the free deployment option (M0).
3. Configure the deployment name as `OrderPulseCluster`.
4. Review the configuration.
5. Create the deployment.

**Deployment configuration**

| Setting | Value |
|---|---|
| Deployment name | OrderPulseCluster |
| Deployment tier | M0 Free |
| Platform | MongoDB Atlas |

## 5. Access Data Explorer

1. Open the deployed cluster.
2. Navigate to Data Explorer.
3. Access the database and collection management interface.

Data Explorer provides a browser-based interface for viewing and managing databases, collections, and documents.

## 6. Create the OrderPulse Database

1. Open Data Explorer.
2. Select the option to create a database.
3. Enter `orderpulse` as the database name.
4. Enter `customers` as the initial collection name.
5. Create the database and collection.

**Initial database structure**

```text
orderpulse
└── customers
```

## 7. Verify the Setup

After completing the setup, verify that:

- The `OrderPulseCluster` deployment exists.
- The `orderpulse` database is available.
- The `customers` collection is visible in Data Explorer.

## 8. Result

The MongoDB Atlas environment is ready for the next stage of the OrderPulse project: creating customer documents and practising MongoDB operations.

## 9. Notes

This guide documents the browser-based setup used for the OrderPulse portfolio project. Configuration options and interface labels may vary as MongoDB Atlas evolves.
