# Google Sheets Schema

Create one Google Spreadsheet and add these 8 tabs with exact header rows.

## Tab 1: BrandProfile
| RunID | AppName | ShortDescription | FullDescription | Tagline | ValueProposition | TargetAudience | Tone | VisualStyle | ImagePromptBase | AppCategory | Keywords | BrandColors | AdminEmail | Status | CreatedAt |

## Tab 2: ContentAssets
| AssetID | RunID | AssetType | URL | AltText | Caption | Platform | CreatedAt |

## Tab 3: ContentQueue
| PostID | RunID | Platform | PostType | BodyText | Hashtags | MediaURLs | SubjectLine | YoutubeTitle | RedditTitle | ScheduledAt | Status | PublishedAt | ExternalPostID | Variant | ErrorMessage | CreatedAt |

## Tab 4: Leads
| LeadID | RunID | Source | Name | Handle | Email | LinkedInURL | TwitterHandle | RedditUsername | Company | JobTitle | RelevanceScore | OutreachChannel | OutreachStatus | OutreachMessage | LastContactedAt | Notes | CreatedAt |

## Tab 5: SEOAndAds
| EntryID | RunID | Type | Value | SearchVolume | Intent | AdCopy | CreatedAt |

## Tab 6: Analytics
| AnalyticsID | PostID | Platform | Impressions | Likes | Comments | Shares | Clicks | EngagementRate | PulledAt |

## Tab 7: ErrorLog
| ErrorID | WorkflowName | NodeName | ErrorMessage | InputData | OccurredAt |

## Tab 8: ABTests
| TestID | Platform | PostType | VariantA_PostID | VariantB_PostID | WinnerVariant | DecisionMetric | TestedAt |

---

## Notes
- All timestamp columns use ISO 8601 format: `2024-01-15T10:30:00.000Z`
- BrandProfile.Status values: `active` | `archived`
- ContentQueue.Status values: `queued` | `published` | `failed` | `skipped`
- Leads.OutreachStatus values: `pending` | `sent` | `replied` | `converted` | `opted_out`
- ContentQueue.Variant values: `A` | `B`
- SEOAndAds.Type values: `seo_meta_tag` | `google_ads_keyword` | `openai_ads_keyword` | `og_tag` | `ad_copy` | `app_store_seo`
