# Summary

Onboarding new people to let them access to the swh infrastructure. This focus only on
ssh and vpn [1] access.

- Name: *Add Name here*
- Gitlab user name: *Add the username here*
- Matrix login: *if any*

# Action

We should have received a demand by email on swh-sysadm@inria.fr (or through other
mediums). The required contents are the ssh public key (.pub file) and a certificate
signed request (.csr file). We then can sign the csr through our openvpn ui [1]

- [ ] Ensure the demand is expected and valid
- [ ] Sign csr through openvpn ui [1]
- [ ] Download csr from openvpn ui
- [ ] Provide signed csr through secured channel (cyphered email, matrix secured channel, ...)
- [ ] Declare unix login in puppet (example mr [2])
- [ ] Deploy the puppet change ^
- [ ] Ensure the ssh access is ok (that validates the vpn setup too)

[1] https://docs.softwareheritage.org/sysadm/user-management/openvpn/openvpn.html#for-admins

[2] https://gitlab.softwareheritage.org/swh/infra/puppet/puppet-swh-site/-/merge_requests/799/diffs

/cc @teams/sysadmin
/confidential
