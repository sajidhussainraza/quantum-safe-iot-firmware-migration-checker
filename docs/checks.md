# Checks

## Secure-boot algorithms not inventoried

Key `secure_boot_algorithms_inventoried`, severity critical, weight 20. Unknown boot signatures cannot be migrated. Fix: Inventory boot-chain algorithms per device family.

## Update channel PQC not planned

Key `update_channel_pqc_planned`, severity critical, weight 18. Firmware updates are the highest-value signature target. Fix: Plan hybrid signing for OTA update packages.

## Device key storage not reviewed

Key `device_key_storage_reviewed`, severity high, weight 14. Extractable keys defeat any algorithm upgrade. Fix: Review secure-element and key-storage design.

## Fleet lifetime not mapped

Key `fleet_lifetime_mapped`, severity high, weight 12. Devices alive in 2040 need decisions today. Fix: Map expected service life against quantum timelines.

## Dual signing not supported

Key `dual_signing_supported`, severity high, weight 12. Transition needs classical plus post-quantum together. Fix: Support dual-signed firmware during migration.

## Rollback protection not checked

Key `rollback_protection_checked`, severity medium, weight 10. Downgrade attacks reintroduce classical-only code. Fix: Verify anti-rollback counters survive migration.

## Vendor roadmap not confirmed

Key `vendor_roadmap_confirmed`, severity medium, weight 8. Silicon without PQC support caps the whole fleet. Fix: Confirm vendor PQC roadmaps in writing.

## Migration timeline not documented

Key `migration_timeline_documented`, severity low, weight 6. Undated IoT migration slips past device lifetimes. Fix: Document phases, owners and dates.
