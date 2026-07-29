# Filtered ANN Search on HNSW: A Quantitative Study

**How badly does HNSW degrade when vector search meets metadata filters — and when does it stop being worth using at all?**

This repo quantifies the well-known but under-measured weakness of HNSW indexes under filtered approximate nearest neighbor (ANN) search, using the public [ann-benchmarks](https://ann-benchmarks.com/) SIFT-128 dataset. It is a preliminary study for my M.S. thesis (in progress) on filtered vector search retrieval.

## Problem

Production vector search almost never runs unfiltered. Recommendations filter by category and brand; RAG filters by tenant, date, and permissions. HNSW handles this badly in both standard strategies:

- **Pre-filtering** restricts the search to filter-passing nodes, fragmenting the graph traversal path.
- **Post-filtering** searches first and filters after, so low-selectivity filters starve the candidate set and collapse recall.

I run the OpenSearch-based similarity engine behind a fashion commerce platform's store recommendations, where category and brand filters hit exactly this trade-off in production.

## Experiments

| Exp | Question |
|---|---|
| **A** | At a fixed search budget (`ef`), how does post-filtering recall@10 collapse as filter selectivity tightens from 100% to 1%? |
| **B** | How much must `ef` grow to recover recall@10 ≥ 0.9 at each selectivity, and what does that cost in latency? |
| **C** | Comparing post-filtering, in-filtering, and pre-filtering (exact search on the filter-passing subset): where does brute force overtake the graph? |

Two filter modes are tested: `random` (passing vectors spread uniformly) and `correlated` (passing vectors clustered in one region — the realistic case for category/brand attributes).

## Preliminary findings

From an initial small-scale run (SIFT-128 reproduction in this notebook):

1. **Recall collapses under post-filtering.** Recall@10 fell from 1.00 (no filter) to ~0.88 at 10% selectivity and ~0.11 at 1% at a fixed budget.
2. **Recovering quality is expensive.** Restoring recall ≥ 0.9 at 1% selectivity required raising `ef` by roughly an order of magnitude (32× in the initial run) — the quality problem converts directly into a cost problem.
3. **A cost-inversion region exists.** Below roughly 20% selectivity, exact brute-force search over the filter-passing subset became faster than graph traversal, i.e., there is a regime where HNSW loses its reason to exist.

## Run it

Google Colab (CPU) takes ~10–15 min end to end:

```
pip install hnswlib h5py
jupyter notebook filtered_ann_hnsw_experiment.ipynb
```

The SIFT-128 dataset (~500 MB) downloads automatically on first run. Scale (`N_BASE`, `EF_SWEEP`, filter mode) is configurable in the CONFIG cell.

## Next steps

- Derive a cost model that auto-selects pre/post/in-filtering by selectivity
- Quantify graph connectivity fragmentation over the filter-passing subset
- Compare against dedicated filtered-ANN methods (ACORN, Filtered-DiskANN)

## 한국어 요약

벡터 검색에서 널리 쓰이는 HNSW 인덱스는 메타데이터 필터 조건과 결합된 탐색에서 구조적 약점이 있다.
필터를 먼저 적용하면(pre-filtering) 그래프 탐색 경로가 끊어지고, 검색 후 필터링하면(post-filtering)
recall 저하와 탐색 비용 증가가 발생한다. 추천에서 유저·상품 임베딩으로 유사 상품을 탐색할 때
카테고리·브랜드 필터가 결합되는 순간 바로 이 문제가 발생하며, 검색·RAG 등 벡터 검색을 쓰는 분야
전반에 공통되는 기반 기술 이슈다.

이 저장소는 해당 문제를 공개 벤치마크(SIFT-128, ann-benchmarks)로 정량 재현하는 예비 실험이다.
소규모 1차 실험에서 확인한 것:

1. **필터 통과율이 낮아질수록 post-filtering의 Recall@10이 급격히 붕괴** — 통과율 100%에서 1.00,
   10%에서 0.88, 1%에서는 0.11까지 하락
2. **recall 0.9 회복에 필요한 탐색 예산(ef)이 64 → 2048로 32배 증가** — 품질 저하가 곧 탐색 비용
   문제로 전환되는 구조
3. **통과율 약 20% 이하에서는 필터 통과 집합에 대한 완전탐색이 HNSW 탐색보다 오히려 빠른 역전 구간
   존재** — 특정 조건에서는 HNSW를 사용할 이유가 사라짐

현재 석사 학위논문(고려대 인공지능융합학과) 주제로 진행 중이며, 실험 코드는
`filtered_ann_hnsw_experiment.ipynb` 참고.

---

*Minsun Park — M.S. student in Applied Artificial Intelligence, Korea University; Data Scientist working on recommendation and search systems.*
