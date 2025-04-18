# OSN - OPE SSL Certificate

## 1  Edit **default.cnf** on Windows

Modify the icluded example **`default.cnf`** or use the included template below (values in \<angle‑brackets\> are site‑specific):

```ini
[ req ]
default_bits       = 2048
default_keyfile    = server.key
prompt             = no
default_md         = sha256
distinguished_name = req_distinguished_name
req_extensions     = v3_req

[ req_distinguished_name ]
C  = US
ST = Washington
L  = <Your-City>               # e.g. Your City
O  = <Your-College>            # e.g. Your College
OU = IT Department
CN = <primary‑FQDN>            # e.g. smc.<site>.osn.wa.gov

[ v3_req ]
keyUsage         = critical, digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName   = @alt_names

[ alt_names ]
DNS.1 = <primary‑FQDN>         # smc.<site>.osn.wa.gov
DNS.2 = <secondary‑FQDN>       # canvas.<site>.osn.wa.gov
DNS.3 = …
```

Save as **`default.cnf`**.

---

## 2  Copy **default.cnf** to the server (any SSH‑based tool)

Target path **`/home/ope`**; choose one example:

```powershell
# OpenSSH scp (Windows 10+)
scp .\default.cnf ope@<server>:/home/ope/
```

*(With WinSCP or FileZilla, drag **default.cnf** into `/home/ope`.)*

---

## 3  Generate key and CSR on Linux OPE Server

```bash
ssh ope@<server>
cd /home/ope

# Private key (2048‑bit RSA)
openssl genrsa -out default.key 2048

# CSR using your config
openssl req -new -key default.key -out default.csr -config default.cnf
```

Create a Certificate Request ticket with Domain Services.

`Service Request/IT STAFF CATALOG/*Domain Services/Certificate Request`

Send **`default.csr`** to Domain Services. **Do not attach it to the ticket.**

---

## 4  Return the signed certificate to Linux OPE Server

Copy the issued file (often `.cer`, `.crt`, or `.p7b`) into `/home/ope` the same way you moved the cnf.

Example:

```powershell
scp .\default.cer ope@<server>:/home/ope/
```

Convert to PEM:

```bash
cd /home/ope
# DER ➜ PEM
openssl x509 -in default.cer -inform DER -out default.crt -outform PEM
# PKCS#7 ➜ PEM
# openssl pkcs7 -print_certs -in default.p7b -out default.crt
```

Verify key & cert match (hashes identical):

```bash
openssl x509 -noout -modulus -in default.crt | openssl md5
openssl rsa  -noout -modulus -in default.key | openssl md5
```

---

## 5  Move key & cert to the live directory

```bash
sudo mv /home/ope/default.key /ope/volumes/gateway/certs/
sudo mv /home/ope/default.crt /ope/volumes/gateway/certs/
```

---

## 6  Restart the OPE stack

```bash
cd /ope/docker_build_files
docker-compose down
./up.sh
```

---

## 7  Validate

* In a browser, visit **`https://smc.<your‑domain>`** (or Canvas at **`https://canvas.<your‑domain>`**) and confirm the connection shows as secure / valid.
* CLI alternative:  
  ```bash
  openssl s_client -connect smc.<domain>:443 -servername smc.<domain>
  ```

If the browser shows a padlock (or `s_client` prints a verified chain), the certificate is correctly deployed.

---

### Quick command cheat‑sheet (Linux side)

```bash
# Copy default.cnf & signed cert into /home/ope first

cd /home/ope
openssl genrsa -out default.key 2048
openssl req -new -key default.key -out default.csr -config default.cnf
# ---- send CSR, receive default.cer ----
openssl x509 -in default.cer -inform DER -out default.crt -outform PEM
sudo mv default.key default.crt /ope/volumes/gateway/certs/
cd /ope/docker_build_files
docker-compose down
./up.sh
```