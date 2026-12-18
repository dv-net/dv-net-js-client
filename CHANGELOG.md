# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.3] - 2026-12-18

- Add refunds of blocked transactions: `estimateRefund`, `sendRefundCode`, `createRefund` and `getRefund`

## [0.1.2] - 2026-09-23

- Replace single-currency rate with bulk `GET /store/currencies/rate` (`getStoreCurrenciesRates`) and include `original_rate` alongside scale-adjusted `rate`

## [0.1.1] - 2025-09-15

- Initial TypeScript SDK for DV Net merchant API
