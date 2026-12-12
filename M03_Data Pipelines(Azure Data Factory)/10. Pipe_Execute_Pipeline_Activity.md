# Execute Pipeline activity

Use the Execute Pipeline activity (shown as **Invoke pipeline** in the activity pane) to run a child pipeline from a parent pipeline. This helps organize a multi-stage data flow into reusable pipelines and control their run order from a master pipeline.

For example, separate pipelines can move data through lakehouse layers:

- Source to bronze (raw data)
- Bronze to silver (integration or cleansed data)
- Silver to gold (consumption-ready data)

<img width="1072" height="409" alt="image" src="https://github.com/user-attachments/assets/04cc657b-912f-49be-9279-e9e6aeb5ed46" />




## Steps

### Step 1: Create a Fabric data pipelines connection

1. Open **Manage connections and gateways**, then select **New**.
2. Choose **Cloud**.
3. Enter a recognizable connection name, such as `connection_fabric_data_pipelines`.
4. Select **Fabric data pipelines** as the connection type.
5. Choose **Workspace identity** for authentication, then create the connection.

Workspace identity lets the connection run the child pipeline without relying on an individual user's credentials.

<img width="469" height="856" alt="image" src="https://github.com/user-attachments/assets/be63842e-5a09-49cc-97ae-76023df274a3" />


### Step 2: Enable workspace identity

1. Open the Fabric workspace's **Workspace settings**.
2. Find **Workspace identity**.
3. Enable it if it is not already enabled. Note the workspace identity name and ID.

The workspace identity is a managed identity backed by an application in Microsoft Entra ID.

<img width="821" height="799" alt="image" src="https://github.com/user-attachments/assets/ac98e1d2-cddc-4acb-a563-12098cdc91c8" />


### Step 3: Grant the workspace identity access

Add the workspace identity as a principal in the workspace that contains the child pipeline. Grant the access needed to run that pipeline, following your organization's least-privilege requirements. Contributor or Member access was used in the demonstration.

If workspace identity is unavailable, ask a Fabric or tenant administrator to check the tenant's Fabric managed-identity settings and any required user/group assignment in the Microsoft Entra enterprise application. These controls vary by organization.

<img width="345" height="333" alt="image" src="https://github.com/user-attachments/assets/3282944d-5ba3-40a8-8355-963f8d6d162a" />


<img width="1618" height="565" alt="image" src="https://github.com/user-attachments/assets/329980ae-3487-4681-ba61-102b3b252f6a" />


### Step 4: Create the parent pipeline

Create a new pipeline to act as the master or parent pipeline. This pipeline will coordinate the child pipelines—for example, running source-to-bronze, bronze-to-silver, and silver-to-gold pipelines in sequence.

### Step 5: Add and configure the Invoke pipeline activity

1. In the parent pipeline's **Activities** pane, find **Invoke pipeline** under **Orchestrate** and add it to the canvas.
2. Select the activity and open **Settings**.
3. Select the Fabric data pipelines connection.
4. Select the workspace and the child pipeline to run.
5. Add and connect more Invoke pipeline activities if the parent needs to call additional child pipelines. Arrange them in the required run order.

<img width="1220" height="640" alt="image" src="https://github.com/user-attachments/assets/b430d9f2-4632-4c3c-b584-c78380c28db5" />


### Step 6: Pass a parameter from the parent to the child

1. In the parent pipeline, create a parameter named `test1`.
2. In the child pipeline, create a parameter named `test` and save the child pipeline.
3. Return to the parent's Invoke pipeline activity and select the child pipeline. The child's parameter should appear in the activity settings.
4. For the child parameter `test`, select **Add dynamic content** and reference the parent's `test1` parameter.
5. Save the parent pipeline. When you run it, provide a value such as `ready` for `test1`.

The parent pipeline's runtime value for `test1` is passed to the child pipeline's `test` parameter.
<img width="947" height="238" alt="image" src="https://github.com/user-attachments/assets/74c7efa9-5d90-48c7-b5df-e9fcf030329f" />

<img width="889" height="441" alt="image" src="https://github.com/user-attachments/assets/3db07d08-f06b-46db-b0be-c0e222168d7d" />


### Step 7: Run and monitor the pipelines

Run the parent pipeline and inspect its run in the **Monitor** view. The parent run is submitted by the user who started it. When the child pipeline is invoked through the workspace-identity connection, its run shows the workspace identity as the submitting identity. Compare the parent and child runs to confirm which identity ran each pipeline.

<img width="1053" height="207" alt="image" src="https://github.com/user-attachments/assets/891838df-8aac-4d7d-9d9c-fe327c199180" />


## Practice checklist

- Create a Fabric data pipelines connection using workspace identity.
- Enable the workspace identity and grant it access to the child pipeline's workspace.
- Create a parent pipeline and add an Invoke pipeline activity.
- Select the connection, workspace, and child pipeline.
- Pass a parent parameter to a child parameter using dynamic content.
- Run the parent pipeline and compare the parent and child runs in Monitor.
