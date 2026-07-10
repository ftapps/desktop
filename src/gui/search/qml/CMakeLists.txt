# SPDX-FileCopyrightText: 2026 Nextcloud GmbH and Nextcloud contributors
# SPDX-License-Identifier: GPL-2.0-or-later

ecm_add_qml_module(nextcloudGuiSearch
  URI com.nextcloud.desktopclient.search
  GENERATE_PLUGIN_SOURCE
  QML_FILES
    SearchWindow.qml
    UnifiedSearchInputContainer.qml
    UnifiedSearchResultFetchMoreTrigger.qml
    UnifiedSearchResultItem.qml
    UnifiedSearchResultItemSkeleton.qml
    UnifiedSearchResultItemSkeletonContainer.qml
    UnifiedSearchResultItemSkeletonGradientRectangle.qml
    UnifiedSearchResultListItem.qml
    UnifiedSearchResultNothingFound.qml
    UnifiedSearchPlaceholderView.qml
    UnifiedSearchResultSectionItem.qml
)
