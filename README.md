#!/bin/bash
# Re-attributes commits made as "Claude" to you and removes the Claude trailers.
# Run inside a fresh clone of OverStarData/OverStarData. It does not push.
set -e
git branch -f backup-before-rewrite
FILTER_BRANCH_SQUELCH_WARNING=1 git filter-branch -f --env-filter '
if [ "$GIT_AUTHOR_EMAIL" = "noreply@anthropic.com" ]; then
  export GIT_AUTHOR_NAME="Mahmoud Kamal" GIT_AUTHOR_EMAIL="mahmoudkamal20518@gmail.com"
fi
if [ "$GIT_COMMITTER_EMAIL" = "noreply@anthropic.com" ]; then
  export GIT_COMMITTER_NAME="Mahmoud Kamal" GIT_COMMITTER_EMAIL="mahmoudkamal20518@gmail.com"
fi' --msg-filter 'sed -e "/^Co-Authored-By: Claude/d" -e "/^Claude-Session:/d"' -- main
echo "Lines still mentioning Claude or Anthropic (should be 0):"
git log main --format='%an %ae %cn %ce%n%B' | grep -ciE 'claude|anthropic' || true
