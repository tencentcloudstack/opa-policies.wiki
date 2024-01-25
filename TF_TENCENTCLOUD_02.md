### Asset
`tencentcloud_instance`

### Description
The cvm does not allow the assignment of public IP addresses, that is, the `allocate_public_ip` field cannot be set to true.

More information: https://registry.terraform.io/providers/tencentcloudstack/tencentcloud/latest/docs/resources/instance

### Example of correct usage
```
resource "tencentcloud_security_group_rule" "sglab_1" {
  security_group_id = tencentcloud_security_group.sglab_1.id
  type              = "ingress"
  cidr_ip           = "10.0.0.0/16"
  ip_protocol       = "TCP"
  port_range        = "80"
  policy            = "ACCEPT"
  description       = "favourite sg rule_1"
}
```
### Example of exception
```
resource "tencentcloud_security_group_rule" "sglab_1" {
  security_group_id = tencentcloud_security_group.sglab_1.id
  type              = "ingress"
  cidr_ip           = "0.0.0.0/0"
  ip_protocol       = "TCP"
  port_range        = "80"
  policy            = "ACCEPT"
  description       = "favourite sg rule_1"
}
```