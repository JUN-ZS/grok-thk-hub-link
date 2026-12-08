# SHQ-POSELOCK · 姿態鎖定 v1.3
> write 01265 · E-SHQ-31 / E-SHQ-32

## 規則

1. Donor 必須可追溯到原景 **TARGET_SOLO** 的動作控制資料。  
2. feet_lock / core_exact **不是** pose pass。  
3. 姿態未過 → **BLOCK** paste / MULTI-RETURN。  
4. 生成條件 = POSE + SHAPE + DESIGN，禁止默認展示站姿。  
5. 機甲錨點 ≠ 人體 DWPose 全套；需 head/chest/hip/limbs/weapon/wing tips。

## 驗收

- E_pose（正規化標點）
- E_sil（Chamfer）
- arm_span / leg_spread / chest yaw / weapon axis
- 門檻用同姿正樣本與展示姿負樣本校準（不得照搬 0.85 ECC）
