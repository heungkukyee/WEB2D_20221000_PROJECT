using System.Collections;
using UnityEngine;

/// <summary>
/// 피격 플래시
/// [v6 fix] MaterialPropertyBlock + SRP Batcher 경고 제거
///          → color fallback 방식으로 단순화
///          9주차 Shader Graph _FlashAmount 교체 예정
/// </summary>
[RequireComponent(typeof(SpriteRenderer))]
public class HitReceiver : MonoBehaviour
{
    [SerializeField] float flashDuration = 0.12f;
    SpriteRenderer _sr; Coroutine _co;

    // Shader Graph 연동용 (9주차)
    static readonly int AID = Shader.PropertyToID("_FlashAmount");
    Material _mat;

    void Awake() { _sr = GetComponent<SpriteRenderer>();
    _mat = _sr.material;  // 복사본 한 번
     }

    void OnDestroy() {
        if (_mat != null) Destroy(_mat);
    }

    public void OnHit()
    {
        if (_co != null) StopCoroutine(_co);
        _co = StartCoroutine(Co());
    }

    IEnumerator Co()
    {
        for (float t = 0; t < flashDuration; t += Time.unscaledDeltaTime)
        {
            SetFlashAmount(1f - t / flashDuration);
            yield return null;
        }
        SetFlashAmount(0f);
    }

    /// <summary>
    /// Shader Graph FlashAmount 프로퍼티 직접 제어 (9주차용)
    /// SRP Batcher 비호환 → 인스턴스 머티리얼 사용
    /// </summary>
    void SetFlashAmount(float v) =>
    _mat.SetFloat(AID, Mathf.Clamp01(v));
    void OnDisable() => SetFlashAmount(0f);

}
