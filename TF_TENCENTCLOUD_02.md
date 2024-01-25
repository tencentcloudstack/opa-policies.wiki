### Asset
`tencentcloud_instance`

### Description
The cvm does not allow the assignment of public IP addresses, that is, the `allocate_public_ip` field cannot be set to true.

More information: https://registry.terraform.io/providers/tencentcloudstack/tencentcloud/latest/docs/resources/instance

### Example of correct usage
```
resource "tencentcloud_instance" "foo" {
  instance_name     = "name"
  availability_zone = "ap-guangzhou-x"
  image_id          = "xxx"
  instance_type     = "xxx"
  system_disk_type  = "CLOUD_PREMIUM"
  data_disks {
    data_disk_type = "CLOUD_PREMIUM"
    data_disk_size = 50
    delete_with_instance = true
  }
}
```
### Example of exception
```
resource "tencentcloud_instance" "foo" {
  instance_name     = "name"
  availability_zone = "ap-guangzhou-x"
  image_id          = "xxx"
  instance_type     = "xxx"
  system_disk_type  = "CLOUD_PREMIUM"
  data_disks {
    data_disk_type = "CLOUD_PREMIUM"
    data_disk_size = 50
    delete_with_instance = false
  }
  allocate_public_ip = true
}
```