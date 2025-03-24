## HOME

## Command Examples

`virsh list | grep vagrant | awk '{print $2}' | xargs -t -L1 virsh domifaddr`