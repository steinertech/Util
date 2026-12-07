# Hyper-V

Example video driver. Copy from to:

- C:\Windows\System32\DriverStore\FileRepository\iigd_dch.inf_amd64_7881794bfc901942 (Host)
- C:\Windows\System32\HostDriverStore\FileRepository\iigd_dch.inf_amd64_7881794bfc901942 (Guest)

# Device Manager (Host)
![](Doc/Driver.png)

# Device Manager (Guest)
![](Doc/Screenshot.png)

# Run on Host
```
Get-VMGpuPartitionAdapter -VMName "Win 11"

Remove-VMGpuPartitionAdapter -VMName "Win 11"

Add-VMGpuPartitionAdapter -VMName "Win 11"
```
