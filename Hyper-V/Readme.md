# Hyper-V

Example video driver

- C:\Windows\System32\DriverStore\FileRepository\iigd_dch.inf_amd64_7881794bfc901942 (Host)
- C:\Windows\System32\HostDriverStore\FileRepository\iigd_dch.inf_amd64_7881794bfc901942 (Guest)

# Device Manager
![](Doc/Screenshot.png)

# Run on Host
```
$vm = "YourVMName"

# 1. Verify your Intel Iris Xe GPU is partitionable
Get-VMHostPartitionableGpu

# 2. Add the GPU partition adapter to the VM
Add-VMGpuPartitionAdapter -VMName $vm

# 3. Allocate GPU resources (adjust values if needed, these are standard defaults)
Set-VMGpuPartitionAdapter -VMName $vm `
    -MinPartitionVRAM 80000000 -MaxPartitionVRAM 100000000 -OptimalPartitionVRAM 100000000 `
    -MinPartitionEncode 80000000 -MaxPartitionEncode 100000000 -OptimalPartitionEncode 100000000 `
    -MinPartitionDecode 80000000 -MaxPartitionDecode 100000000 -OptimalPartitionDecode 100000000 `
    -MinPartitionCompute 80000000 -MaxPartitionCompute 100000000 -OptimalPartitionCompute 100000000

# 4. Configure memory mapping for the VM
Set-VM -GuestControlledCacheTypes $true -VMName $vm
Set-VM -LowMemoryMappedIoSpace 1Gb -VMName $vm
Set-VM -HighMemoryMappedIoSpace 32Gb -VMName $vm
```