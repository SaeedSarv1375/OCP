Here's a complete Markdown document with the instructions and a Bash script.

---

OpenShift Mirroring Setup & Configuration Guide

This guide documents the steps to download and configure oc, kubectl, and oc-mirror for OpenShift 4.18.41, along with mirroring the required images using an ImageSetConfiguration.

---

Prerequisites

· Pull secret saved in ~/Downloads/pull-secret
· Linux (x86_64)
· jq, wget, tar, vim installed
· Podman installed and running

---

1. Download and Install oc & kubectl (Version-specific)

Note: Always match the oc version with your OpenShift cluster version.

```bash
# Download the specific version
wget https://mirror.openshift.com/pub/openshift-v4/x86_64/clients/ocp/4.18.41/openshift-client-linux-amd64-rhel9.tar.gz -P ~/Downloads

# Extract
tar -zxvf ~/Downloads/openshift-client-linux-amd64-rhel9.tar.gz -C ~/Downloads

# Make executable
chmod +x ~/Downloads/oc ~/Downloads/kubectl

# Move to system PATH
sudo mv ~/Downloads/oc ~/Downloads/kubectl /usr/local/bin/

# Verify
oc version
```

---

2. Download and Install oc-mirror (Latest Version)

```bash
# Download latest oc-mirror
wget https://mirror.openshift.com/pub/openshift-v4/x86_64/clients/ocp/latest/oc-mirror.rhel9.tar.gz -P ~/Downloads

# Extract
tar -zxvf ~/Downloads/oc-mirror.rhel9.tar.gz -C ~/Downloads

# Make executable
chmod +x ~/Downloads/oc-mirror

# Move to system PATH
sudo mv ~/Downloads/oc-mirror /usr/local/bin/

# Verify
oc mirror version
```

Note: Share the downloaded .tar.gz file (oc-mirror.rhel9.tar.gz) with your team if needed.

---

3. Configure Pull Secret for Podman

```bash
# Extract and format pull secret
cat ~/Downloads/pull-secret | jq . > ./auths.json

# Create containers config directory
mkdir -p $XDG_RUNTIME_DIR/containers

# Copy auth file
cp ./auths.json $XDG_RUNTIME_DIR/containers/auth.json

# Restart Podman
sudo systemctl restart podman

# Login to Red Hat registry
podman login registry.redhat.io
```

---

4. Create ImageSetConfiguration

Create file imageset-config.yaml with the following content:

```yaml
kind: ImageSetConfiguration
apiVersion: mirror.openshift.io/v2alpha1
mirror:
  platform:
    channels:
    - name: stable-4.18
      type: ocp
      minVersion: 4.18.41
      maxVersion: 4.18.41
    graph: true
  operators:
  - catalog: registry.redhat.io/redhat/redhat-operator-index:v4.18
    packages:
    - name: cluster-logging
      channels:
      - name: stable-6.4
    - name: cluster-observability-operator
      channels:
      - name: stable
    - name: container-security-operator
      channels:
      - name: stable-3.16
    - name: loki-operator
      channels:
      - name: stable-6.4
    - name: openshift-gitops-operator
      channels:
      - name: latest
  helm: {}
```

---

5. Run oc mirror

```bash
oc mirror --config=./imageset-config.yaml file://ocp-4-18-41 --v2
```

This will start downloading all required images.

---

6. Package Output for Distribution

After completion, inside ocp-4-18-41/ you will find:

· mirror_000001.tar
· working-dir/ directory

Compress the working directory:

```bash
tar -czvf working-dir.tar.gz working-dir/
```

Files to share with your team:

· mirror_000001.tar
· working-dir.tar.gz

---

Complete Bash Script

Save the following as setup-openshift-mirror.sh:

```bash
#!/bin/bash
set -e

echo "=== OpenShift Mirror Setup Script ==="

# Variables
OC_VERSION="4.18.41"
OC_URL="https://mirror.openshift.com/pub/openshift-v4/x86_64/clients/ocp/${OC_VERSION}/openshift-client-linux-amd64-rhel9.tar.gz"
OC_MIRROR_URL="https://mirror.openshift.com/pub/openshift-v4/x86_64/clients/ocp/latest/oc-mirror.rhel9.tar.gz"
DOWNLOAD_DIR="$HOME/Downloads"

# Step 1: Download and install oc
echo "Downloading oc client ${OC_VERSION}..."
wget $OC_URL -P $DOWNLOAD_DIR
tar -zxvf $DOWNLOAD_DIR/openshift-client-linux-amd64-rhel9.tar.gz -C $DOWNLOAD_DIR
chmod +x $DOWNLOAD_DIR/oc $DOWNLOAD_DIR/kubectl
sudo mv $DOWNLOAD_DIR/oc $DOWNLOAD_DIR/kubectl /usr/local/bin/
oc version --client

# Step 2: Download and install oc-mirror
echo "Downloading latest oc-mirror..."
wget $OC_MIRROR_URL -P $DOWNLOAD_DIR
tar -zxvf $DOWNLOAD_DIR/oc-mirror.rhel9.tar.gz -C $DOWNLOAD_DIR
chmod +x $DOWNLOAD_DIR/oc-mirror
sudo mv $DOWNLOAD_DIR/oc-mirror /usr/local/bin/
oc mirror version

# Step 3: Configure pull secret
echo "Configuring pull secret..."
cat $DOWNLOAD_DIR/pull-secret | jq . > ./auths.json
mkdir -p $XDG_RUNTIME_DIR/containers
cp ./auths.json $XDG_RUNTIME_DIR/containers/auth.json
sudo systemctl restart podman
podman login registry.redhat.io

# Step 4: Create imageset-config.yaml
echo "Creating imageset-config.yaml..."
cat > imageset-config.yaml << 'EOF'
kind: ImageSetConfiguration
apiVersion: mirror.openshift.io/v2alpha1
mirror:
  platform:
    channels:
    - name: stable-4.18
      type: ocp
      minVersion: 4.18.41
      maxVersion: 4.18.41
    graph: true
  operators:
  - catalog: registry.redhat.io/redhat/redhat-operator-index:v4.18
    packages:
    - name: cluster-logging
      channels:
      - name: stable-6.4
    - name: cluster-observability-operator
      channels:
      - name: stable
    - name: container-security-operator
      channels:
      - name: stable-3.16
    - name: loki-operator
      channels:
      - name: stable-6.4
    - name: openshift-gitops-operator
      channels:
      - name: latest
  helm: {}
EOF

# Step 5: Run oc mirror
echo "Starting oc-mirror. This will take a while..."
oc mirror --config=./imageset-config.yaml file://ocp-4-18-41 --v2

# Step 6: Package working directory
echo "Packaging working directory..."
tar -czvf working-dir.tar.gz working-dir/

echo "=== Done ==="
echo "Output files:"
echo "  - ocp-4-18-41/mirror_000001.tar"
echo "  - working-dir.tar.gz"
```

Make the script executable and run:

```bash
chmod +x setup-openshift-mirror.sh
./setup-openshift-mirror.sh
```

---

Important Notes

· Always match oc client version with your cluster version
· Use the latest oc-mirror binary for compatibility
· The mirroring process can take a long time depending on network bandwidth
· Ensure sufficient disk space (50GB+ recommended)
