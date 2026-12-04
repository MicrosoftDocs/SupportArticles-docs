---
title: Configure GRUB and sysrq access proactively with Azure Serial Console to reduce VM downtime
description: Configure GRUB and sysrq on Linux distributions to enable single user and recovery mode access in Azure VMs. Follow these steps to cut recovery time.
services: virtual-machines
documentationcenter: ''
manager: dcscontentpm
ms.topic: troubleshooting
author: kaushika-msft
ms.author: kaushika
ms.reviewer: mimckitt, mbifeld
tags: azure-resource-manager
ms.custom: sap:Cannot connect to my VM
ms.service: azure-virtual-machines
ms.collection: linux
ms.tgt_pltfrm: vm-linux
ms.workload: infrastructure-services
ms.date: 12/03/2026
ai-usage: ai-assisted
---

# Configure GRUB and sysrq access proactively with Azure Serial Console to reduce VM downtime

**Applies to:** :heavy_check_mark: Linux VMs

[!INCLUDE [VM assist troubleshooting tools](~/includes/azure/vmassist-include.md)]

## Summary

This article shows how to configure the Grand Unified Bootloader (GRUB) and the Azure Serial Console to ensure you have access to recovery options for your Linux virtual machine (VM) in Azure.

Having access to the Serial Console and GRUB improves recovery times of your infrastructure-as-a-service (IaaS) Linux VM in most cases. GRUB offers recovery options that otherwise would take longer to recover your VM.

The reasons to perform a VM recovery are many and can be attributed to the following scenarios:

- Corrupt file systems, kernel, or Master Boot Record (MBR)
- Failed kernel upgrades
- Incorrect GRUB kernel parameters
- Incorrect fstab configurations
- Firewall configurations
- Lost password
- Mangled OpenSSH server daemon (sshd) configurations files
- Networking configurations

Many other scenarios are detailed in [Common scenarios for accessing the Serial Console](./serial-console-linux.md#common-scenarios-for-accessing-the-serial-console).

Verify that you can access GRUB and the Serial Console on your VMs deployed in Azure.

> [!NOTE]
> If you're new to Serial Console, see [Azure Serial Console for Linux](./serial-console-linux.md).

> [!TIP]
> Ensure you take backups of files before making changes.

Watch the following video to see how you can quickly recover your Linux VM once you have access to GRUB.

[Recover Linux VM Video](https://youtu.be/KevOc3d_SG4)

There are a number of methods to help recovery of Linux VMs. In a Cloud environment, this process can been challenging.
Progress is being made continually to tooling and features to ensure services are recovered quickly.

With Serial Console, you can interact with your Linux VM as if you were at a system's console.

You can manipulate many configuration files including how the kernel boots.

The more experienced Linux and Unix system admins can appreciate the **single user** and  **emergency modes** that are accessible via the Serial Console making Disk Swap and VM deletion for many recovery scenarios redundant.

The method of recovery depends on the problem being experienced, for example a lost or misplaced password can be reset through [Azure portal](https://portal.azure.com) options >  **Reset Password**. The **Reset Password** feature is known as an Extension and communicates with the Linux Guest agent.

Other extensions, such as **Custom Script**, are also available. However, these options require that the Linux **waagent** be up and in a healthy state which isn't always the case.

:::image type="content" source="media/serial-console-grub-proactive-configuration/agent-status.png" alt-text="Screenshot of the Agent status on the Properties page in the Azure portal." lightbox="media/serial-console-grub-proactive-configuration/agent-status.png":::

Ensuring you have access to Serial Console and GRUB means that a password change or an incorrect configuration can be rectified in a matter of minutes instead of hours. You can even force the VM to boot from an alternative kernel should you have multiple kernels on disk in the scenario where your primary kernel becomes corrupt.

:::image type="content" source="media/serial-console-grub-proactive-configuration/more-kernel-updated.png" alt-text="Screenshot of the boot selected OS screen in GRUB, which shows multiple kernels can be chosen." lightbox="media/serial-console-grub-proactive-configuration/more-kernel-updated.png":::

## Suggested order of recovery methods

Follow this order of guidance when attempting to recover your Linux VM:

- Azure Serial Console
- [Disk Swap](/azure/virtual-machines/windows/os-disk-swap)
- Legacy Method

## Disk swap video

If you don't have access to GRUB, watch this [Linux Recovery Scripts](https://youtu.be/m5t0GZ5oGAc) video. It demonstrates how you can easily automate the disk swap procedure to recover your VM.

## Challenges with default GRUB and sysrq access

Not all Linux Azure VMs are configured by default for GRUB access and neither are they all configured to be interrupted with the sysrq commands. Some older distributions, such as SLES 11, aren't configured to display sign-in prompts in Serial Console.

In this article, we'll review various Linux distributions and document configurations on how to make GRUB available.

## Configure a Linux VM to accept SysRq keys

The sysrq key is enabled on some newer Linux distributions by default, although on others it might be configured for accepting values only for certain SysRq functions. On older distributions, it might be disabled completely.

The SysRq feature is useful for rebooting a crashed or non-responding VM directly from the Azure Serial Console, also helpful in gaining access to the GRUB menu, alternatively restarting a VM from another portal window or ssh session might drop your current console connection thus expiring GRUB Timeouts to which are used to display the GRUB menu.
The VM must be configured to accept a value of 1 for the kernel parameter, which enables all functions of sysrq or 128, which allows reboot and poweroff functions.

[Enable sysrq video](https://youtu.be/0doqFRrHz_Mc)

To configure the VM to accept a reboot via SysRq commands on the Azure portal, you need to set a value of 1 for the kernel parameter kernel.sysrq.

For this configuration to persist a reboot, add an entry to the file **sysctl.conf**.

```bash
sudo echo kernel.sysrq = 1 >> /etc/sysctl.conf
```

To configure the kernel parameter dynamically, use the following command.

```bash
sudo sysctl -w kernel.sysrq=1
```

If you don't have **root** access or sudo is broken, it's not possible to configure sysrq from a shell prompt.

You can enable sysrq in this scenario using the Azure portal. This method can be beneficial if the  **sudoers.d/waagent** file has become broken or has been deleted.

Using the Azure portal **Operations -> Run Command -> RunShellScript** feature, requires the waagent process be healthy. You can then inject this command to enable sysrq.

```bash
sudo sysctl -w kernel.sysrq=1 ; sudo echo kernel.sysrq = 1 >> /etc/sysctl.conf
```

The injected command should appear as shown in the following screenshot.

:::image type="content" source="media/serial-console-grub-proactive-configuration/run-command-script.png" alt-text="Screenshot of the RunShellScript window when you inject the command." lightbox="media/serial-console-grub-proactive-configuration/run-command-script.png":::

Once completed, select **Send** > **Send SysRq Command** in the Serial Console to verify that a reboot is possible.

:::image type="content" source="media/serial-console-grub-proactive-configuration/send-sysrq-command.png" alt-text="Screenshot of the Send SysRq Command option in the Send menu in the Serial Console toolbar." lightbox="media/serial-console-grub-proactive-configuration/send-sysrq-command.png":::

Select **Reboot**, and then select **Send SysRq**.

:::image type="content" source="media/serial-console-grub-proactive-configuration/reboot.png" alt-text="Screenshot of the Reboot option selected in the Send SysRq Command dialog." lightbox="media/serial-console-grub-proactive-configuration/reboot.png":::

The system should log a reset message such as this one.

:::image type="content" source="media/serial-console-grub-proactive-configuration/reset.png" alt-text="Screenshot of the reset message log in the command-line interface." lightbox="media/serial-console-grub-proactive-configuration/reset.png":::

## Ubuntu GRUB configuration

By default you should be able to access GRUB by holding down **Esc** key during the VM boot, if the GRUB menu isn't presented you can force and keep the GRUB menu on screen in the Azure Serial Console by using one of these options.

### Option 1*- Force GRUB to be displayed on screen

Update the file **/etc/default/grub.d/50-cloudimg-settings.cfg** to keep the GRUB menu on screen for the specified TIMEOUT.
You aren't required to hit **Esc** as GRUB will be displayed immediately.

```output
GRUB_TIMEOUT=5
GRUB_TIMEOUT_STYLE=menu
```

### Option 2 - Allows for Esc to be pressed before booting

Similar behavior can be experienced by making changes to the file **/etc/default/grub** and observe a 3-second timeout to hit **Esc**

Comment out these two lines.

```output
#GRUB_HIDDEN_TIMEOUT=0
#GRUB_HIDDEN_TIMEOUT_QUIET=true
```

And then add this line.

```output
GRUB_TIMEOUT_STYLE=countdown
```

Make sure the serial-getty@ttyS0.service is enabled so that systemd provides a sign-in prompt on that console.

```
sudo systemctl enable serial-getty@ttyS0.service
sudo systemctl start serial-getty@ttyS0.service
```

## Ubuntu Recovery Mode

Additional recovery and clean-up options are available for Ubuntu via GRUB however these settings are only accessible if you configure kernel parameters accordingly.
Failure to configure this kernel boot parameter would force the Recovery menu to be sent to the Azure Diagnostics and not to the Azure Serial Console.
You can obtain access to the Ubuntu Recovery Menu by following these steps:

1. Interrupt the BOOT process and access the GRUB menu.
1. Select **Advanced Options for Ubuntu** and press Enter.

:::image type="content" source="media/serial-console-grub-proactive-configuration/advanced-option-ubuntu.png" alt-text="Screenshot of the Serial Console with Advanced options for Ubuntu selected." lightbox="media/serial-console-grub-proactive-configuration/advanced-option-ubuntu.png":::

1. Select the line displaying *(recovery mode)*. Don't press Enter but press "e" instead.

:::image type="content" source="media/serial-console-grub-proactive-configuration/recovery-mode-ubuntu.png" alt-text="Screenshot of the Serial Console with a recovery mode version selected." lightbox="media/serial-console-grub-proactive-configuration/recovery-mode-ubuntu.png":::

1. Locate the line that loads the kernel and substitute the last parameter **nomodeset** with **console=ttyS0**.

```output
linux /boot/vmlinuz-4.15.0-1023-azure root=UUID=21b294f1-25bd-4265-9c4e-d6e4aeb57e97 ro recovery nomodeset

change to

linux /boot/vmlinuz-4.15.0-1023-azure root=UUID=21b294f1-25bd-4265-9c4e-d6e4aeb57e97 ro recovery console=ttyS0
```

:::image type="content" source="media/serial-console-grub-proactive-configuration/change-value-ubuntu.png" alt-text="Screenshot of the Serial Console with the changed kernel parameter value." lightbox="media/serial-console-grub-proactive-configuration/change-value-ubuntu.png":::

1. Press **Ctrl-x** to start and load the kernel.

You should now see these additional options.

:::image type="content" source="media/serial-console-grub-proactive-configuration/additional-recovery-options-ubuntu.png" alt-text="Screenshot of the Serial Console at the Recovery Menu, which offers additional recovery options." lightbox="media/serial-console-grub-proactive-configuration/additional-recovery-options-ubuntu.png":::

## Red Hat GRUB configuration

### Red Hat 8.6+ GRUB configuration

The default /etc/default/grub configuration on these versions is adequately configured.

```output
GRUB_TIMEOUT=10
GRUB_DISTRIBUTOR="$(sed 's, release .*$,,g' /etc/system-release)"
GRUB_DEFAULT=saved
GRUB_DISABLE_SUBMENU=true
GRUB_TERMINAL_OUTPUT="console"
GRUB_CMDLINE_LINUX="crashkernel=auto console=tty1 console=ttyS0 earlyprintk=ttyS0 rootdelay=300"
GRUB_DISABLE_RECOVERY="true"
GRUB_ENABLE_BLSCFG=true

GRUB_TIMEOUT_STYLE=countdown
GRUB_TERMINAL="serial console"
GRUB_SERIAL_COMMAND="serial --speed=115200 --unit=0 --word=8 --parity=no --stop=1"
```

Make sure the serial-getty@ttyS0.service is enabled so that systemd provides a sign-in prompt on that console.

```
sudo systemctl enable serial-getty@ttyS0.service
sudo systemctl start serial-getty@ttyS0.service
```

## SUSE GRUB configuration

### SLES 15 SP5 GRUB configuration

The default /etc/default/grub configuration on these versions is adequately configured.

```output
GRUB_DEFAULT=0
GRUB_HIDDEN_TIMEOUT=0
GRUB_HIDDEN_TIMEOUT_QUIET=true
GRUB_TIMEOUT=1
GRUB_CMDLINE_LINUX_DEFAULT="console=ttyS0 net.ifnames=0 dis_ucode_ldr earlyprintk=ttyS0 multipath=off nvme_core.io_timeout=240 rootdelay=300 scsi_mod.use_blk_mq=1 USE_BY_UUID_DEVICE_NAMES=1 systemd.unified_cgroup_hierarchy=1"
GRUB_CMDLINE_LINUX=""


GRUB_DISTRIBUTOR="SLES15-SP5"
GRUB_GFXMODE=auto
GRUB_TERMINAL_INPUT="serial"
GRUB_TERMINAL_OUTPUT="serial"
GRUB_TIMEOUT_STYLE=countdow
```

Make sure the serial-getty@ttyS0.service is enabled so that systemd provides a sign-in prompt on that console.

```
sudo systemctl enable serial-getty@ttyS0.service
sudo systemctl start serial-getty@ttyS0.service
```

### SLES 12 SP1 GRUB configuration

Either use YaST bootloader as per [these instructions](./serial-console-grub-single-user-mode.md#grub-access-in-suse-sles) or add/change to /etc/default/grub the following parameters.

```output
GRUB_CMDLINE_LINUX_DEFAULT="console=ttyS0 net.ifnames=0 dis_ucode_ldr earlyprintk=ttyS0 multipath=off nvme_core.io_timeout=240 rootdelay=300 scsi_mod.use_blk_mq=1 USE_BY_UUID_DEVICE_NAMES=1 systemd.unified_cgroup_hierarchy=1"
GRUB_TERMINAL_INPUT="serial"
GRUB_TERMINAL_OUTPUT="serial"
GRUB_TIMEOUT=10
GRUB_TIMEOUT_STYLE=countdown
```

Recreate the grub.cfg.

```bash
grub2-mkconfig -o /boot/grub2/grub.cfg
```

Make sure the serial-getty@ttyS0.service is enabled so that systemd provides a sign-in prompt on that console.

```
sudo systemctl enable serial-getty@ttyS0.service
sudo systemctl start serial-getty@ttyS0.service
```

This configuration should enable the message **Press any key to continue** to appear on the console for five seconds.

It then displays the GRUB menu for an additional five seconds. By pressing the down arrow you interrupt the counter and select a kernel you want to boot. Do one of the following: 

- Append the keyword **single** for single user mode that requires root password to be set.
- Append the command **init=/bin/bash** to the kernel boot line. This loads the kernel but ensures that the init program is replaced by a bash shell.

You can now gain access to a shell without having to enter a password. You can then proceed to update password for Linux accounts or make other configuration changes.

## Force the kernel to boot to a bash prompt

Having access to GRUB allows you to interrupt the initialization process this interaction is useful for many recovery procedures.
If you don't have root password and single user requires you to have a root password, you can boot the kernel replacing the init program with a bash prompt – this interrupt can be achieved by appending init=/bin/bash to the kernel boot line.

:::image type="content" source="media/serial-console-grub-proactive-configuration/bash-kernel-boot.png" alt-text="Screenshot of a console with the updated kernel boot line that includes init=/bin/bash." lightbox="media/serial-console-grub-proactive-configuration/bash-kernel-boot.png":::

Remount your / (root) file system RW using the command.

```bash
mount -o remount,rw /
```

:::image type="content" source="media/serial-console-grub-proactive-configuration/bash-remount.png" alt-text="Screenshot of a console showing the command to remount the root file system as read-write." lightbox="media/serial-console-grub-proactive-configuration/bash-remount.png":::

You can now perform root password change or many other Linux configuration changes.

:::image type="content" source="media/serial-console-grub-proactive-configuration/bash-change-password.png" alt-text="Screenshot of a console where you can change the root password and other configuration settings." lightbox="media/serial-console-grub-proactive-configuration/bash-change-password.png":::

Restart the VM with this command.

```bash
/sbin/reboot -f
```

## Access single user mode in GRUB

You might need to access the VM in single user or emergency mode. Select the kernel you wish to boot or interrupt using arrow keys.
Enter the desired mode by appending the keyword **single** or **1** to the kernel boot line.
On RHEL systems, you can also append **rd.break**.

For more information on how to access single user mode, see [Use Azure Serial Console to access GRUB and single-user mode](serial-console-grub-single-user-mode.md).

:::image type="content" source="media/serial-console-grub-proactive-configuration/single-user-ubuntu.png" alt-text="Screenshot of the Ubuntu entry in the boot selected OS screen in GRUB." lightbox="media/serial-console-grub-proactive-configuration/single-user-ubuntu.png":::

## References

- [Azure Serial Console](serial-console-linux.md)